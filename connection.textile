#!/bin/bash

search_word="ConnectToBPCD"
client_count=0
current_count=0

# Process command-line arguments
while [[ $# -gt 0 ]]; do
    key="$1"
    case $key in
        -fileread)
        check_client_file="$2"
        shift
        ;;
        *)
        # Ignore any other arguments
        ;;
    esac
    shift
done

# Check if the check-client file is provided
if [[ -z "$check_client_file" ]]; then
    echo "Please provide the check-client file using the -fileread option."
    exit 1
fi

# Validate the existence of the check-client file
if [[ ! -f "$check_client_file" ]]; then
    echo "The check-client file '$check_client_file' does not exist."
    exit 1
fi

# Create a timestamp for the report file
timestamp=$(date +"%Y-%m-%d_%H-%M-%S")
report_file="client-connection-report_$timestamp.txt"

# Function to process each client
process_client() {
    client=$1
    
    # Calculate the progress percentage
    ((current_count++))
    if [[ $client_count -ne 0 ]]; then
        progress=$((current_count * 100 / client_count))
    else
        progress=0
    fi
    
    # Print the progress and client count
    printf "[%3d%%] Processing client %d/%d: %s\n" "$progress" "$current_count" "$client_count" "$client"
    
    # Run the command and capture all output
    /usr/openv/netbackup/bin/admincmd/bptestbpcd -client "$client" -verbose -connect_timeout 120 > output.txt 2>&1
    
    if grep -q "$search_word" output.txt; then
        echo "$client failed to connect with error $(tail -1 output.txt)" >> client-connection-status.txt
        echo "Client: $client ; Status: Failed" >> "$report_file"
    else
        # Extract the desired fields from the output
        patch_version=$(awk '/PATCH_VERSION/ {printf "%s ", $3}' output.txt)
        nb_machine_type=$(awk '/NB_MACHINE_TYPE/ {print $3}' output.txt)
        
        # Append the information to the report file as a single line with semicolon separation
        echo "Client: $client ; Status: Connected ; PATCH_VERSION: $patch_version; NB_MACHINE_TYPE: $nb_machine_type" >> "$report_file"
    fi
}

# Read the check-client file and count the number of clients
while IFS= read -r client || [[ -n "$client" ]]; do
    if [[ -n "$client" ]]; then
        ((client_count++))
    fi
done < "$check_client_file"

# Process clients in background processes
while IFS= read -r client || [[ -n "$client" ]]; do
    process_client "$client" &
    ((current_count++))
    
    # Limit the number of background processes to 3
    if ((current_count % 3 == 0)); then
        wait
    fi
done < "$check_client_file"

# Wait for any remaining background processes to finish
wait

# Print the final progress
printf "[%3d%%] Processing client %d/%d: Done!\n" 100 "$client_count" "$client_count"

# Append the file date and time stamp to the report file
echo "Report generated on: $timestamp" >> "$report_file"