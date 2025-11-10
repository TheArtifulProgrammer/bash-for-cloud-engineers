# Bash Scripting for Cloud Engineers

## From Beginner to Advanced

> A practical guide with real-world cloud engineering scenarios

---

## Table of Contents

1. [Introduction](#introduction)
2. [Getting Started](#getting-started)
3. [Beginner Level](#beginner-level)
4. [Intermediate Level](#intermediate-level)
5. [Advanced Level](#advanced-level)
6. [Cloud-Specific Patterns](#cloud-specific-patterns)
7. [Best Practices & Security](#best-practices--security)
8. [Real-World Projects](#real-world-projects)

---

## Introduction

### Why Bash for Cloud Engineering?

As a cloud engineer, you'll use Bash to:

- **Automate infrastructure provisioning** (AWS, Azure, GCP)
- **Manage CI/CD pipelines** (Jenkins, GitLab, GitHub Actions)
- **Monitor and troubleshoot** systems and services
- **Process logs and metrics** from cloud services
- **Orchestrate container deployments** (Docker, Kubernetes)
- **Handle backup and disaster recovery** operations

### What You'll Learn

This guide progresses from basic scripting to advanced cloud automation patterns you'll use daily in production environments.

---

## Getting Started

### The Shebang Line

Every Bash script starts with a shebang (`#!`) that tells the system which interpreter to use:

```bash
#!/bin/bash
```

**Why it matters:** In cloud environments, you might encounter different shells (`sh`, `bash`, `zsh`). The shebang ensures your script runs with the correct interpreter.

**Cloud scenario:** When running scripts in Docker containers or EC2 instances, the default shell might vary. Always specify your interpreter.

### Making Scripts Executable

```bash
# Create a script
echo '#!/bin/bash' > hello.sh
echo 'echo "Hello, Cloud Engineer!"' >> hello.sh

# Make it executable
chmod +x hello.sh

# Run it
./hello.sh
```

**Cloud scenario:** When deploying scripts to EC2 user data or Lambda custom runtimes, executable permissions matter.

---

## Beginner Level

### 1. Variables

Variables store data that your scripts can use and manipulate.

#### Basic Variables

```bash
#!/bin/bash

# Variable assignment (no spaces around =)
CLOUD_PROVIDER="AWS"
REGION="us-east-1"
INSTANCE_COUNT=5

# Using variables
echo "Deploying to $CLOUD_PROVIDER in region $REGION"
echo "Total instances: $INSTANCE_COUNT"
```

**Output:**

```sh
Deploying to AWS in region us-east-1
Total instances: 5
```

#### Environment Variables

```bash
#!/bin/bash

# Reading environment variables
echo "Current user: $USER"
echo "Home directory: $HOME"
echo "Path: $PATH"

# Setting environment variables for child processes
export AWS_PROFILE="production"
export AWS_DEFAULT_REGION="us-west-2"
```

**Cloud scenario:** AWS CLI, Azure CLI, and kubectl all rely on environment variables for configuration.

#### Command Substitution

```bash
#!/bin/bash

# Capture command output in variables
CURRENT_DATE=$(date +%Y-%m-%d)
HOSTNAME=$(hostname)
DISK_USAGE=$(df -h / | awk 'NR==2 {print $5}')

echo "Backup report for $HOSTNAME on $CURRENT_DATE"
echo "Disk usage: $DISK_USAGE"
```

**Cloud scenario:** Generate timestamped backup files or log entries.

### 2. User Input

#### Reading Input

```bash
#!/bin/bash

echo "AWS Resource Provisioning Script"
read -p "Enter environment (dev/staging/prod): " ENVIRONMENT
read -p "Enter instance type: " INSTANCE_TYPE
read -sp "Enter database password: " DB_PASSWORD  # -s hides input
echo  # New line after hidden input

echo "Provisioning $INSTANCE_TYPE in $ENVIRONMENT environment"
```

**Cloud scenario:** Interactive deployment scripts that prompt for configuration.

#### Input with Defaults

```bash
#!/bin/bash

read -p "Enter AWS region [us-east-1]: " REGION
REGION=${REGION:-us-east-1}  # Use default if empty

echo "Using region: $REGION"
```

### 3. Comments and Documentation

```bash
#!/bin/bash

#############################################
# Script: deploy-app.sh
# Description: Deploys application to ECS
# Author: Cloud Engineering Team
# Date: 2025-01-10
#############################################

# Configuration variables
CLUSTER_NAME="production-cluster"  # ECS cluster name

# This function checks if Docker is running
# Required before building images
check_docker() {
    # Implementation here
    :  # Null command (placeholder)
}

: '
Multi-line comment:
This script handles:
- Building Docker images
- Pushing to ECR
- Updating ECS service
'
```

**Best practice:** Document what the script does, especially for production automation.

### 4. Basic Conditionals

#### If Statements

```bash
#!/bin/bash

# Check if EC2 instance is running
INSTANCE_STATE="running"

if [ "$INSTANCE_STATE" = "running" ]; then
    echo "Instance is healthy"
elif [ "$INSTANCE_STATE" = "stopped" ]; then
    echo "Instance is stopped - starting it now"
else
    echo "Unknown instance state: $INSTANCE_STATE"
fi
```

#### File and Directory Tests

```bash
#!/bin/bash

CONFIG_FILE="/etc/app/config.yaml"

# Check if config file exists
if [ -f "$CONFIG_FILE" ]; then
    echo "Config file found"
else
    echo "ERROR: Config file missing"
    exit 1
fi

# Check if directory exists
if [ ! -d "/var/log/app" ]; then
    echo "Creating log directory"
    mkdir -p /var/log/app
fi
```

**Cloud scenario:** Validate configuration files before deploying applications.

#### Common Test Operators

```bash
#!/bin/bash

# File tests
[ -e file ]   # File exists
[ -f file ]   # Is a regular file
[ -d dir ]    # Is a directory
[ -r file ]   # File is readable
[ -w file ]   # File is writable
[ -x file ]   # File is executable
[ -s file ]   # File has size > 0

# String tests
[ -z "$str" ]      # String is empty
[ -n "$str" ]      # String is not empty
[ "$a" = "$b" ]    # Strings are equal
[ "$a" != "$b" ]   # Strings are not equal

# Numeric tests
[ "$a" -eq "$b" ]  # Equal
[ "$a" -ne "$b" ]  # Not equal
[ "$a" -lt "$b" ]  # Less than
[ "$a" -gt "$b" ]  # Greater than
[ "$a" -le "$b" ]  # Less than or equal
[ "$a" -ge "$b" ]  # Greater than or equal

# Logical operators
[ condition1 ] && [ condition2 ]  # AND
[ condition1 ] || [ condition2 ]  # OR
[ ! condition ]                   # NOT
```

#### Practical Example: Health Check Script

```bash
#!/bin/bash

# Health check for application server
SERVICE_NAME="nginx"
THRESHOLD=80

# Check if service is running
if systemctl is-active --quiet "$SERVICE_NAME"; then
    echo "[OK] $SERVICE_NAME is running"
else
    echo "[CRITICAL] $SERVICE_NAME is not running"
    exit 2
fi

# Check disk usage
DISK_USAGE=$(df -h / | awk 'NR==2 {print $5}' | sed 's/%//')
if [ "$DISK_USAGE" -ge "$THRESHOLD" ]; then
    echo "[WARNING] Disk usage is ${DISK_USAGE}%"
    exit 1
else
    echo "[OK] Disk usage is ${DISK_USAGE}%"
fi

echo "All checks passed"
exit 0
```

**Cloud scenario:** Use in AWS CloudWatch custom metrics or Kubernetes liveness probes.

### 5. Loops

#### For Loops

```bash
#!/bin/bash

# Loop through a list of regions
for REGION in us-east-1 us-west-2 eu-west-1; do
    echo "Checking resources in $REGION"
    aws ec2 describe-instances --region $REGION --query 'Reservations[].Instances[].InstanceId'
done

# Loop through files
for LOG_FILE in /var/log/app/*.log; do
    echo "Processing $LOG_FILE"
    gzip "$LOG_FILE"
done

# C-style for loop
for ((i=1; i<=5; i++)); do
    echo "Attempt $i of 5"
    sleep 1
done
```

**Cloud scenario:** Deploy resources across multiple regions or process log files.

#### While Loops

```bash
#!/bin/bash

# Wait for service to be ready
MAX_ATTEMPTS=30
ATTEMPT=0

while [ $ATTEMPT -lt $MAX_ATTEMPTS ]; do
    if curl -s http://localhost:8080/health > /dev/null; then
        echo "Service is ready!"
        break
    fi

    ATTEMPT=$((ATTEMPT + 1))
    echo "Waiting for service... attempt $ATTEMPT/$MAX_ATTEMPTS"
    sleep 2
done

if [ $ATTEMPT -eq $MAX_ATTEMPTS ]; then
    echo "Service failed to start"
    exit 1
fi
```

**Cloud scenario:** Wait for ELB health checks or RDS instance availability.

#### Reading Files Line by Line

```bash
#!/bin/bash

# Process a list of servers
while IFS= read -r SERVER; do
    echo "Deploying to $SERVER"
    ssh "$SERVER" 'sudo systemctl restart app'
done < servers.txt
```

**Cloud scenario:** Batch operations across multiple servers from an inventory file.

### 6. Functions

```bash
#!/bin/bash

# Function definition
check_service() {
    local service_name=$1  # Local variable

    if systemctl is-active --quiet "$service_name"; then
        return 0  # Success
    else
        return 1  # Failure
    fi
}

# Function with output
get_instance_ip() {
    local instance_id=$1
    aws ec2 describe-instances \
        --instance-ids "$instance_id" \
        --query 'Reservations[0].Instances[0].PublicIpAddress' \
        --output text
}

# Using functions
if check_service "nginx"; then
    echo "Nginx is running"
fi

IP=$(get_instance_ip "i-1234567890abcdef0")
echo "Instance IP: $IP"
```

**Cloud scenario:** Reusable functions for common cloud operations.

#### Function with Multiple Return Values

```bash
#!/bin/bash

# Get instance details (returns via echo)
get_instance_details() {
    local instance_id=$1
    local ip=$(aws ec2 describe-instances --instance-ids "$instance_id" \
        --query 'Reservations[0].Instances[0].PublicIpAddress' --output text)
    local state=$(aws ec2 describe-instances --instance-ids "$instance_id" \
        --query 'Reservations[0].Instances[0].State.Name' --output text)

    echo "$ip $state"
}

# Using the function
read IP_ADDRESS STATE <<< $(get_instance_details "i-1234567890abcdef0")
echo "IP: $IP_ADDRESS, State: $STATE"
```

### 7. Arrays

```bash
#!/bin/bash

# Declare an array
REGIONS=("us-east-1" "us-west-2" "eu-west-1" "ap-southeast-1")

# Access elements
echo "First region: ${REGIONS[0]}"
echo "All regions: ${REGIONS[@]}"
echo "Number of regions: ${#REGIONS[@]}"

# Loop through array
for REGION in "${REGIONS[@]}"; do
    echo "Processing $REGION"
done

# Add to array
REGIONS+=("eu-central-1")

# Associative arrays (Bash 4+)
declare -A INSTANCE_TYPES
INSTANCE_TYPES["web"]="t3.medium"
INSTANCE_TYPES["db"]="r5.large"
INSTANCE_TYPES["cache"]="r6g.xlarge"

echo "Web server type: ${INSTANCE_TYPES["web"]}"

# Loop through associative array
for COMPONENT in "${!INSTANCE_TYPES[@]}"; do
    echo "$COMPONENT: ${INSTANCE_TYPES[$COMPONENT]}"
done
```

**Cloud scenario:** Manage lists of resources, regions, or configuration mappings.

---

## Intermediate Level

### 1. Advanced String Manipulation

```bash
#!/bin/bash

URL="https://myapp.example.com:8443/api/v1/users"

# String length
echo "Length: ${#URL}"

# Substring extraction
echo "Protocol: ${URL:0:5}"  # First 5 characters

# Remove prefix pattern
echo "${URL#*/}"      # Remove shortest match from start
echo "${URL##*/}"     # Remove longest match from start (gets "users")

# Remove suffix pattern
echo "${URL%/*}"      # Remove shortest match from end
echo "${URL%%/*}"     # Remove longest match from end (gets "https:")

# Replace
echo "${URL/example/prod}"      # Replace first occurrence
echo "${URL//\//-}"             # Replace all occurrences (/ with -)

# Case conversion (Bash 4+)
ENVIRONMENT="PRODUCTION"
echo "${ENVIRONMENT,,}"  # Lowercase: production
echo "${ENVIRONMENT^^}"  # Uppercase: PRODUCTION
```

**Cloud scenario:** Parse URLs, extract resource names, format log messages.

#### Practical Example: Parse S3 URI

```bash
#!/bin/bash

parse_s3_uri() {
    local s3_uri=$1

    # Remove s3:// prefix
    local path="${s3_uri#s3://}"

    # Extract bucket name (everything before first /)
    local bucket="${path%%/*}"

    # Extract key (everything after first /)
    local key="${path#*/}"

    echo "Bucket: $bucket"
    echo "Key: $key"
}

parse_s3_uri "s3://my-bucket/data/logs/2025/01/app.log"
# Output:
# Bucket: my-bucket
# Key: data/logs/2025/01/app.log
```

### 2. Command-Line Arguments

```bash
#!/bin/bash

# Access arguments
echo "Script name: $0"
echo "First argument: $1"
echo "Second argument: $2"
echo "All arguments: $@"
echo "Number of arguments: $#"

# Shift arguments
shift  # Removes $1, $2 becomes $1, etc.

# Example usage
if [ $# -lt 2 ]; then
    echo "Usage: $0 <environment> <region>"
    exit 1
fi

ENVIRONMENT=$1
REGION=$2

echo "Deploying to $ENVIRONMENT in $REGION"
```

#### Using getopts for Options

```bash
#!/bin/bash

# Parse command-line options
usage() {
    echo "Usage: $0 -e <environment> -r <region> [-v]"
    echo "  -e  Environment (dev/staging/prod)"
    echo "  -r  AWS Region"
    echo "  -v  Verbose mode"
    exit 1
}

VERBOSE=false

while getopts "e:r:vh" opt; do
    case $opt in
        e) ENVIRONMENT=$OPTARG ;;
        r) REGION=$OPTARG ;;
        v) VERBOSE=true ;;
        h) usage ;;
        \?) echo "Invalid option: -$OPTARG" >&2; usage ;;
    esac
done

# Check required arguments
if [ -z "$ENVIRONMENT" ] || [ -z "$REGION" ]; then
    echo "Error: Missing required arguments"
    usage
fi

$VERBOSE && echo "Verbose mode enabled"
echo "Environment: $ENVIRONMENT"
echo "Region: $REGION"
```

**Cloud scenario:** Create flexible deployment scripts with various options.

### 3. Exit Codes and Error Handling

```bash
#!/bin/bash

# Exit codes: 0 = success, 1-255 = error
# Stop on first error
set -e

# Stop on undefined variables
set -u

# Pipe failures cause script to fail
set -o pipefail

# Combine all three
set -euo pipefail

# Custom error handling
deploy_app() {
    aws ecs update-service --cluster prod --service web --force-new-deployment

    if [ $? -eq 0 ]; then
        echo "Deployment successful"
        return 0
    else
        echo "Deployment failed"
        return 1
    fi
}

# Trap errors
trap 'echo "Error on line $LINENO"' ERR

# Trap exit for cleanup
cleanup() {
    echo "Cleaning up temporary files"
    rm -f /tmp/deploy-*.tmp
}
trap cleanup EXIT
```

**Cloud scenario:** Ensure deployments fail fast and clean up resources.

#### Practical Example: Robust Deployment Script

```bash
#!/bin/bash

set -euo pipefail

# Color output
RED='\033[0;31m'
GREEN='\033[0;32m'
YELLOW='\033[1;33m'
NC='\033[0m' # No Color

log_info() {
    echo -e "${GREEN}[INFO]${NC} $1"
}

log_warn() {
    echo -e "${YELLOW}[WARN]${NC} $1"
}

log_error() {
    echo -e "${RED}[ERROR]${NC} $1" >&2
}

# Error handler
error_handler() {
    log_error "Deployment failed on line $1"
    # Send alert to Slack/PagerDuty
    exit 1
}

trap 'error_handler $LINENO' ERR

# Cleanup function
cleanup() {
    if [ $? -ne 0 ]; then
        log_warn "Rolling back changes"
        # Rollback logic here
    fi
}
trap cleanup EXIT

# Main deployment
log_info "Starting deployment"

log_info "Building Docker image"
docker build -t myapp:latest .

log_info "Pushing to ECR"
docker push 123456789.dkr.ecr.us-east-1.amazonaws.com/myapp:latest

log_info "Updating ECS service"
aws ecs update-service --cluster prod --service web --force-new-deployment

log_info "Deployment completed successfully"
```

### 4. Process Management

```bash
#!/bin/bash

# Run command in background
long_running_task &
TASK_PID=$!

echo "Task running with PID: $TASK_PID"

# Wait for background process
wait $TASK_PID
echo "Task completed with exit code: $?"

# Check if process is running
if ps -p $TASK_PID > /dev/null; then
    echo "Process is running"
fi

# Kill process
kill $TASK_PID

# Run multiple background tasks
for i in {1..5}; do
    (
        echo "Worker $i starting"
        sleep 2
        echo "Worker $i done"
    ) &
done

# Wait for all background jobs
wait
echo "All workers completed"
```

**Cloud scenario:** Parallel processing of cloud resources, concurrent API calls.

### 5. Working with JSON (using jq)

```bash
#!/bin/bash

# AWS CLI returns JSON - parse with jq
# Get all running EC2 instances
aws ec2 describe-instances \
    --filters "Name=instance-state-name,Values=running" \
    --query 'Reservations[].Instances[].[InstanceId,PrivateIpAddress,Tags[?Key==`Name`].Value|[0]]' \
    --output json | jq -r '.[] | @tsv'

# Parse JSON file
CONFIG='{"database": {"host": "localhost", "port": 5432}}'

# Extract values
DB_HOST=$(echo "$CONFIG" | jq -r '.database.host')
DB_PORT=$(echo "$CONFIG" | jq -r '.database.port')

echo "Database: $DB_HOST:$DB_PORT"

# Create JSON
cat <<EOF > config.json
{
  "environment": "$ENVIRONMENT",
  "region": "$REGION",
  "timestamp": "$(date -u +%Y-%m-%dT%H:%M:%SZ)"
}
EOF
```

**Cloud scenario:** Parse AWS CLI output, process CloudFormation templates, handle API responses.

#### Practical Example: List All EC2 Instances with Details

```bash
#!/bin/bash

# Get instance details as JSON
INSTANCES=$(aws ec2 describe-instances --output json)

# Parse and display in table format
echo "$INSTANCES" | jq -r '
  .Reservations[].Instances[] |
  select(.State.Name == "running") |
  [
    .InstanceId,
    .InstanceType,
    .PrivateIpAddress,
    (.Tags[]? | select(.Key == "Name") | .Value)
  ] |
  @tsv
' | column -t -s $'\t' -N "Instance ID,Type,IP,Name"
```

### 6. Working with APIs

```bash
#!/bin/bash

# GET request
curl -s https://api.github.com/repos/torvalds/linux

# GET with headers
curl -s -H "Authorization: Bearer $TOKEN" \
    https://api.example.com/v1/resources

# POST request
curl -X POST \
    -H "Content-Type: application/json" \
    -d '{"name": "test", "active": true}' \
    https://api.example.com/v1/resources

# Check response code
RESPONSE=$(curl -s -w "%{http_code}" https://api.example.com/health)
HTTP_CODE="${RESPONSE: -3}"

if [ "$HTTP_CODE" -eq 200 ]; then
    echo "API is healthy"
else
    echo "API returned $HTTP_CODE"
fi
```

**Cloud scenario:** Health checks, webhook notifications, API integrations.

#### Practical Example: Slack Notification Function

```bash
#!/bin/bash

send_slack_notification() {
    local webhook_url=$1
    local message=$2
    local color=${3:-"good"}  # good, warning, danger

    local payload=$(cat <<EOF
{
  "attachments": [
    {
      "color": "$color",
      "text": "$message",
      "footer": "Deployed by $(whoami) from $(hostname)",
      "ts": $(date +%s)
    }
  ]
}
EOF
    )

    curl -X POST -H 'Content-type: application/json' \
        --data "$payload" "$webhook_url"
}

# Usage
SLACK_WEBHOOK="https://hooks.slack.com/services/YOUR/WEBHOOK/URL"
send_slack_notification "$SLACK_WEBHOOK" "Deployment completed successfully" "good"
```

### 7. Regular Expressions

```bash
#!/bin/bash

# Pattern matching with =~
EMAIL="user@example.com"

if [[ $EMAIL =~ ^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$ ]]; then
    echo "Valid email"
fi

# Extract matches
LOG_LINE="2025-01-10 14:23:45 ERROR: Connection timeout"

if [[ $LOG_LINE =~ ([0-9]{4}-[0-9]{2}-[0-9]{2}).*ERROR:.*$ ]]; then
    DATE="${BASH_REMATCH[1]}"
    echo "Error occurred on: $DATE"
fi

# Using grep
grep -E "ERROR|CRITICAL" /var/log/app.log

# Using sed for find/replace
sed 's/old-domain.com/new-domain.com/g' config.txt
```

**Cloud scenario:** Parse logs, validate input, extract data from text files.

---

## Advanced Level

### 1. Advanced Functions and Scope

```bash
#!/bin/bash

# Function library pattern
source /usr/local/lib/cloud-functions.sh

# Function with multiple return mechanisms
deploy_and_verify() {
    local service=$1
    local region=$2

    # Local array
    local -a deployment_steps=(
        "Building image"
        "Pushing to registry"
        "Updating service"
        "Verifying health"
    )

    for step in "${deployment_steps[@]}"; do
        echo "Step: $step"
    done

    # Return structured data
    cat <<EOF
{
  "service": "$service",
  "region": "$region",
  "status": "success",
  "timestamp": "$(date -Iseconds)"
}
EOF
}

# Capture output
RESULT=$(deploy_and_verify "web-api" "us-east-1")
echo "$RESULT" | jq .
```

### 2. Here Documents and Here Strings

```bash
#!/bin/bash

# Here document (multi-line input)
cat <<EOF > /etc/app/config.yaml
database:
  host: ${DB_HOST}
  port: ${DB_PORT}
  name: ${DB_NAME}
environment: ${ENVIRONMENT}
EOF

# Here document without variable expansion
cat <<'EOF' > script.sh
#!/bin/bash
echo "This $VARIABLE won't be expanded"
EOF

# Here document to command
mysql -u root -p"$PASSWORD" <<EOF
CREATE DATABASE IF NOT EXISTS myapp;
USE myapp;
CREATE TABLE IF NOT EXISTS users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    username VARCHAR(50) NOT NULL
);
EOF

# Here string (single line)
grep "ERROR" <<< "$LOG_OUTPUT"

# SSH with here document
ssh user@server <<'ENDSSH'
    cd /opt/app
    docker-compose pull
    docker-compose up -d
ENDSSH
```

**Cloud scenario:** Generate config files, execute remote commands, pass multi-line input.

### 3. Advanced Parameter Expansion

```bash
#!/bin/bash

# Default values
REGION=${AWS_REGION:-us-east-1}          # Use default if unset
TIMEOUT=${TIMEOUT:=30}                   # Set default if unset
REQUIRED_VAR=${DATABASE_URL:?Error: DATABASE_URL not set}  # Error if unset

# String operations
FILENAME="backup-2025-01-10.tar.gz"

echo "${FILENAME%.tar.gz}"        # Remove suffix: backup-2025-01-10
echo "${FILENAME#backup-}"        # Remove prefix: 2025-01-10.tar.gz
echo "${FILENAME//-/_}"           # Replace: backup_2025_01_10.tar.gz

# Array operations
SERVERS=(web1 web2 web3)
echo "${SERVERS[@]}"              # All elements
echo "${SERVERS[@]:1:2}"          # Slice: web2 web3
echo "${#SERVERS[@]}"             # Length: 3

# Indirect variable reference
VAR_NAME="AWS_REGION"
echo "${!VAR_NAME}"               # Prints value of AWS_REGION

# Pattern-based array filtering
declare -A INSTANCES
INSTANCES[web-prod-1]="running"
INSTANCES[web-prod-2]="running"
INSTANCES[db-prod-1]="running"

# Get all keys matching pattern
echo "${!INSTANCES[@]}"
for key in "${!INSTANCES[@]}"; do
    [[ $key == web* ]] && echo "$key: ${INSTANCES[$key]}"
done
```

### 4. Process Substitution

```bash
#!/bin/bash

# Compare outputs of two commands
diff <(aws ec2 describe-instances --region us-east-1 | jq -r '.Reservations[].Instances[].InstanceId' | sort) \
     <(aws ec2 describe-instances --region us-west-2 | jq -r '.Reservations[].Instances[].InstanceId' | sort)

# Multiple inputs to a command
paste <(echo "Instance") <(echo "Status")

# While loop with process substitution
while read -r instance_id; do
    echo "Processing $instance_id"
done < <(aws ec2 describe-instances --query 'Reservations[].Instances[].InstanceId' --output text)
```

**Cloud scenario:** Compare resources across regions, process streaming data.

### 5. Advanced Error Handling and Debugging

```bash
#!/bin/bash

# Debug mode
DEBUG=${DEBUG:-false}

debug() {
    $DEBUG && echo "[DEBUG] $*" >&2
}

# Verbose error handling
set -euo pipefail

# Custom error trap
error_exit() {
    local line=$1
    local command=$2
    local code=$3

    echo "ERROR: Command '$command' failed with exit code $code on line $line" >&2

    # Send metrics to CloudWatch
    aws cloudwatch put-metric-data \
        --namespace "DeploymentScripts" \
        --metric-name "FailureCount" \
        --value 1 \
        --dimensions Script="$0"

    exit "$code"
}

trap 'error_exit $LINENO "$BASH_COMMAND" $?' ERR

# Try-catch pattern
execute_with_retry() {
    local max_attempts=$1
    shift
    local command="$@"
    local attempt=1

    while [ $attempt -le $max_attempts ]; do
        debug "Attempt $attempt of $max_attempts: $command"

        if eval "$command"; then
            debug "Command succeeded"
            return 0
        else
            local exit_code=$?
            debug "Command failed with exit code $exit_code"

            if [ $attempt -eq $max_attempts ]; then
                echo "Command failed after $max_attempts attempts" >&2
                return $exit_code
            fi

            local backoff=$((attempt * 2))
            debug "Retrying in $backoff seconds..."
            sleep $backoff
        fi

        attempt=$((attempt + 1))
    done
}

# Usage
execute_with_retry 3 "curl -f https://api.example.com/health"
```

### 6. Parallel Processing

```bash
#!/bin/bash

# Function to process single item
process_instance() {
    local instance_id=$1
    echo "Processing $instance_id"
    # Simulate work
    sleep 2
    echo "$instance_id completed"
}

export -f process_instance  # Export function for subshells

# Get list of instances
INSTANCES=$(aws ec2 describe-instances \
    --query 'Reservations[].Instances[].InstanceId' \
    --output text)

# Process in parallel (4 at a time)
echo "$INSTANCES" | xargs -P 4 -I {} bash -c 'process_instance {}'

# Using GNU parallel (if available)
# parallel -j 4 process_instance ::: $INSTANCES

# Manual parallel processing
PIDS=()

for instance in $INSTANCES; do
    process_instance "$instance" &
    PIDS+=($!)

    # Limit concurrent processes
    if [ ${#PIDS[@]} -ge 4 ]; then
        wait -n  # Wait for any one job to finish
        PIDS=()
    fi
done

# Wait for remaining jobs
wait
```

**Cloud scenario:** Process multiple S3 objects, update many EC2 instances simultaneously.

### 7. Advanced Scripting Patterns

#### Singleton Pattern (Lock File)

```bash
#!/bin/bash

LOCKFILE="/var/lock/deploy.lock"
LOCKFD=200

# Acquire lock
acquire_lock() {
    eval "exec $LOCKFD>$LOCKFILE"

    if ! flock -n $LOCKFD; then
        echo "Another instance is running" >&2
        exit 1
    fi
}

# Release lock
release_lock() {
    flock -u $LOCKFD
}

trap release_lock EXIT

acquire_lock
echo "Lock acquired, starting deployment"
# Your deployment code here
```

#### Configuration Management

```bash
#!/bin/bash

# Load configuration from multiple sources
load_config() {
    # Default config
    CONFIG_FILE="${CONFIG_FILE:-/etc/app/config.sh}"

    # Load system config
    [ -f "$CONFIG_FILE" ] && source "$CONFIG_FILE"

    # Load user config
    [ -f "$HOME/.apprc" ] && source "$HOME/.apprc"

    # Environment variables override
    export DATABASE_HOST="${DATABASE_HOST:-localhost}"
    export DATABASE_PORT="${DATABASE_PORT:-5432}"
}

# Validate configuration
validate_config() {
    local required_vars=(DATABASE_HOST DATABASE_PORT API_KEY)

    for var in "${required_vars[@]}"; do
        if [ -z "${!var}" ]; then
            echo "Error: $var is not set" >&2
            return 1
        fi
    done

    return 0
}

load_config
validate_config || exit 1
```

#### State Machine Pattern

```bash
#!/bin/bash

# Deployment state machine
STATE="init"

state_init() {
    echo "Initializing deployment"
    validate_prerequisites && STATE="build" || STATE="failed"
}

state_build() {
    echo "Building application"
    docker build -t myapp:latest . && STATE="test" || STATE="failed"
}

state_test() {
    echo "Running tests"
    docker run myapp:latest npm test && STATE="deploy" || STATE="failed"
}

state_deploy() {
    echo "Deploying to production"
    deploy_to_ecs && STATE="verify" || STATE="rollback"
}

state_verify() {
    echo "Verifying deployment"
    check_health && STATE="complete" || STATE="rollback"
}

state_rollback() {
    echo "Rolling back deployment"
    rollback_deployment
    STATE="failed"
}

state_failed() {
    echo "Deployment failed"
    send_alert "Deployment failed at state: $STATE"
    exit 1
}

state_complete() {
    echo "Deployment completed successfully"
    send_notification "Deployment successful"
    exit 0
}

# Main loop
while true; do
    case $STATE in
        init)     state_init ;;
        build)    state_build ;;
        test)     state_test ;;
        deploy)   state_deploy ;;
        verify)   state_verify ;;
        rollback) state_rollback ;;
        failed)   state_failed ;;
        complete) state_complete ;;
        *) echo "Unknown state: $STATE"; exit 1 ;;
    esac
done
```

---

## Cloud-Specific Patterns

### 1. AWS CLI Automation

#### EC2 Instance Management

```bash
#!/bin/bash

# Launch EC2 instance
launch_instance() {
    local name=$1
    local instance_type=${2:-t3.micro}
    local ami_id=${3:-ami-0c55b159cbfafe1f0}  # Amazon Linux 2

    aws ec2 run-instances \
        --image-id "$ami_id" \
        --instance-type "$instance_type" \
        --key-name "my-key-pair" \
        --security-group-ids "sg-12345678" \
        --subnet-id "subnet-12345678" \
        --tag-specifications "ResourceType=instance,Tags=[{Key=Name,Value=$name}]" \
        --query 'Instances[0].InstanceId' \
        --output text
}

# Wait for instance to be running
wait_for_instance() {
    local instance_id=$1

    echo "Waiting for instance $instance_id to be running..."
    aws ec2 wait instance-running --instance-ids "$instance_id"
    echo "Instance is running"
}

# Get instance details
get_instance_ip() {
    local instance_id=$1

    aws ec2 describe-instances \
        --instance-ids "$instance_id" \
        --query 'Reservations[0].Instances[0].PublicIpAddress' \
        --output text
}

# Usage
INSTANCE_ID=$(launch_instance "web-server-01" "t3.small")
wait_for_instance "$INSTANCE_ID"
IP=$(get_instance_ip "$INSTANCE_ID")
echo "Instance $INSTANCE_ID is available at $IP"
```

#### S3 Operations

```bash
#!/bin/bash

# Sync local directory to S3 with logging
sync_to_s3() {
    local source_dir=$1
    local s3_bucket=$2
    local s3_prefix=$3

    local log_file="/var/log/s3-sync-$(date +%Y%m%d-%H%M%S).log"

    aws s3 sync "$source_dir" "s3://$s3_bucket/$s3_prefix" \
        --delete \
        --exclude ".git/*" \
        --exclude "*.tmp" \
        2>&1 | tee "$log_file"

    if [ ${PIPESTATUS[0]} -eq 0 ]; then
        echo "Sync completed successfully"
        return 0
    else
        echo "Sync failed - check $log_file"
        return 1
    fi
}

# Create lifecycle policy
create_s3_lifecycle() {
    local bucket=$1

    cat > /tmp/lifecycle.json <<EOF
{
    "Rules": [
        {
            "Id": "ArchiveOldLogs",
            "Status": "Enabled",
            "Prefix": "logs/",
            "Transitions": [
                {
                    "Days": 30,
                    "StorageClass": "STANDARD_IA"
                },
                {
                    "Days": 90,
                    "StorageClass": "GLACIER"
                }
            ],
            "Expiration": {
                "Days": 365
            }
        }
    ]
}
EOF

    aws s3api put-bucket-lifecycle-configuration \
        --bucket "$bucket" \
        --lifecycle-configuration file:///tmp/lifecycle.json
}

# Generate pre-signed URL
generate_presigned_url() {
    local bucket=$1
    local key=$2
    local expiration=${3:-3600}  # Default 1 hour

    aws s3 presign "s3://$bucket/$key" --expires-in "$expiration"
}
```

#### RDS Management

```bash
#!/bin/bash

# Create RDS snapshot
create_rds_snapshot() {
    local db_instance=$1
    local snapshot_id="$db_instance-$(date +%Y%m%d-%H%M%S)"

    echo "Creating snapshot: $snapshot_id"
    aws rds create-db-snapshot \
        --db-instance-identifier "$db_instance" \
        --db-snapshot-identifier "$snapshot_id"

    echo "Waiting for snapshot to complete..."
    aws rds wait db-snapshot-completed \
        --db-snapshot-identifier "$snapshot_id"

    echo "Snapshot completed: $snapshot_id"
}

# Restore from snapshot
restore_rds_snapshot() {
    local snapshot_id=$1
    local new_instance_id=$2

    aws rds restore-db-instance-from-db-snapshot \
        --db-instance-identifier "$new_instance_id" \
        --db-snapshot-identifier "$snapshot_id"

    aws rds wait db-instance-available \
        --db-instance-identifier "$new_instance_id"
}
```

### 2. Docker and Container Operations

```bash
#!/bin/bash

# Build and push to ECR
build_and_push_ecr() {
    local app_name=$1
    local version=${2:-latest}
    local aws_account_id=$(aws sts get-caller-identity --query Account --output text)
    local region=$(aws configure get region)
    local ecr_url="$aws_account_id.dkr.ecr.$region.amazonaws.com"

    # ECR login
    echo "Logging into ECR..."
    aws ecr get-login-password --region "$region" | \
        docker login --username AWS --password-stdin "$ecr_url"

    # Build image
    echo "Building Docker image..."
    docker build -t "$app_name:$version" .

    # Tag for ECR
    docker tag "$app_name:$version" "$ecr_url/$app_name:$version"
    docker tag "$app_name:$version" "$ecr_url/$app_name:latest"

    # Push to ECR
    echo "Pushing to ECR..."
    docker push "$ecr_url/$app_name:$version"
    docker push "$ecr_url/$app_name:latest"

    echo "Image pushed: $ecr_url/$app_name:$version"
}

# Clean up old Docker images
cleanup_docker() {
    local days_old=${1:-7}

    echo "Removing containers older than $days_old days..."
    docker container prune -f --filter "until=${days_old}d"

    echo "Removing images older than $days_old days..."
    docker image prune -a -f --filter "until=${days_old}d"

    echo "Removing unused volumes..."
    docker volume prune -f

    echo "Disk usage after cleanup:"
    docker system df
}

# Health check for containerized app
check_container_health() {
    local container_name=$1
    local health_endpoint=${2:-/health}

    local port=$(docker port "$container_name" | grep -oP '\d+$' | head -1)
    local url="http://localhost:$port$health_endpoint"

    if curl -sf "$url" > /dev/null; then
        echo "Container $container_name is healthy"
        return 0
    else
        echo "Container $container_name is unhealthy"
        docker logs --tail 50 "$container_name"
        return 1
    fi
}
```

### 3. Kubernetes Operations

```bash
#!/bin/bash

# Deploy to Kubernetes
k8s_deploy() {
    local namespace=$1
    local deployment=$2
    local image=$3

    kubectl set image deployment/"$deployment" \
        "$deployment=$image" \
        --namespace="$namespace" \
        --record

    kubectl rollout status deployment/"$deployment" \
        --namespace="$namespace" \
        --timeout=5m
}

# Rollback deployment
k8s_rollback() {
    local namespace=$1
    local deployment=$2

    echo "Rolling back $deployment in namespace $namespace"
    kubectl rollout undo deployment/"$deployment" \
        --namespace="$namespace"

    kubectl rollout status deployment/"$deployment" \
        --namespace="$namespace"
}

# Get pod logs
k8s_get_logs() {
    local namespace=$1
    local label_selector=$2
    local lines=${3:-100}

    local pods=$(kubectl get pods \
        --namespace="$namespace" \
        --selector="$label_selector" \
        --output=jsonpath='{.items[*].metadata.name}')

    for pod in $pods; do
        echo "=== Logs from $pod ==="
        kubectl logs "$pod" \
            --namespace="$namespace" \
            --tail="$lines"
        echo ""
    done
}

# Scale deployment
k8s_scale() {
    local namespace=$1
    local deployment=$2
    local replicas=$3

    kubectl scale deployment/"$deployment" \
        --namespace="$namespace" \
        --replicas="$replicas"

    echo "Scaled $deployment to $replicas replicas"
}

# Check resource utilization
k8s_resource_usage() {
    local namespace=${1:-default}

    echo "=== Node Resources ==="
    kubectl top nodes

    echo ""
    echo "=== Pod Resources in namespace: $namespace ==="
    kubectl top pods --namespace="$namespace"
}
```

### 4. Terraform Automation

```bash
#!/bin/bash

# Terraform wrapper with validation
terraform_apply() {
    local environment=$1
    local auto_approve=${2:-false}

    # Select workspace
    terraform workspace select "$environment" || \
        terraform workspace new "$environment"

    # Initialize
    echo "Initializing Terraform..."
    terraform init -upgrade

    # Validate
    echo "Validating configuration..."
    terraform validate || return 1

    # Format check
    echo "Checking formatting..."
    terraform fmt -check -recursive || {
        echo "Running terraform fmt..."
        terraform fmt -recursive
    }

    # Plan
    echo "Creating plan..."
    local plan_file="tfplan-$environment-$(date +%Y%m%d-%H%M%S)"
    terraform plan -out="$plan_file" -var-file="environments/$environment.tfvars"

    # Apply
    if [ "$auto_approve" = true ]; then
        terraform apply "$plan_file"
    else
        echo "Review the plan above."
        read -p "Apply changes? (yes/no): " confirm
        if [ "$confirm" = "yes" ]; then
            terraform apply "$plan_file"
        else
            echo "Apply cancelled"
            return 1
        fi
    fi

    # Cleanup plan file
    rm -f "$plan_file"
}

# Terraform state management
terraform_state_backup() {
    local environment=$1
    local backup_bucket="my-terraform-states"
    local backup_key="backups/$environment/terraform.tfstate.$(date +%Y%m%d-%H%M%S)"

    terraform workspace select "$environment"

    # Pull latest state
    terraform state pull > /tmp/terraform.tfstate

    # Upload to S3
    aws s3 cp /tmp/terraform.tfstate "s3://$backup_bucket/$backup_key"

    echo "State backed up to s3://$backup_bucket/$backup_key"
    rm -f /tmp/terraform.tfstate
}
```

### 5. CI/CD Pipeline Scripts

```bash
#!/bin/bash

# Complete CI/CD pipeline script
set -euo pipefail

# Configuration
APP_NAME="myapp"
ENVIRONMENT=$1
AWS_REGION="us-east-1"
ECR_REGISTRY="123456789.dkr.ecr.us-east-1.amazonaws.com"
ECS_CLUSTER="production"
ECS_SERVICE="web"

# Functions library
source /usr/local/lib/cicd-functions.sh

log_info "Starting CI/CD pipeline for $APP_NAME"

# Stage 1: Build
log_info "Stage 1: Building application"
run_tests() {
    log_info "Running unit tests"
    npm test

    log_info "Running integration tests"
    npm run test:integration

    log_info "Running linters"
    npm run lint
}

build_artifact() {
    log_info "Building application"
    npm run build

    log_info "Building Docker image"
    local version=$(git rev-parse --short HEAD)
    docker build -t "$APP_NAME:$version" .
    echo "$version"
}

# Stage 2: Security Scan
security_scan() {
    local image=$1

    log_info "Scanning for vulnerabilities"
    trivy image "$image"

    log_info "Checking for secrets"
    docker run --rm "$image" detect-secrets scan
}

# Stage 3: Push to Registry
push_to_registry() {
    local version=$1
    local image_uri="$ECR_REGISTRY/$APP_NAME:$version"

    log_info "Logging into ECR"
    aws ecr get-login-password --region "$AWS_REGION" | \
        docker login --username AWS --password-stdin "$ECR_REGISTRY"

    log_info "Pushing image"
    docker tag "$APP_NAME:$version" "$image_uri"
    docker push "$image_uri"

    echo "$image_uri"
}

# Stage 4: Deploy
deploy_to_environment() {
    local image_uri=$1
    local environment=$2

    log_info "Deploying to $environment"

    # Update task definition
    local task_def=$(create_task_definition "$image_uri" "$environment")

    # Update service
    aws ecs update-service \
        --cluster "$ECS_CLUSTER" \
        --service "$ECS_SERVICE-$environment" \
        --task-definition "$task_def" \
        --force-new-deployment

    # Wait for deployment
    log_info "Waiting for deployment to complete"
    aws ecs wait services-stable \
        --cluster "$ECS_CLUSTER" \
        --services "$ECS_SERVICE-$environment"
}

# Stage 5: Smoke Tests
smoke_tests() {
    local environment=$1
    local endpoint=$(get_service_endpoint "$environment")

    log_info "Running smoke tests against $endpoint"

    # Health check
    execute_with_retry 5 "curl -sf $endpoint/health"

    # Basic functionality test
    local response=$(curl -sf "$endpoint/api/status")
    if echo "$response" | jq -e '.status == "ok"' > /dev/null; then
        log_info "Smoke tests passed"
        return 0
    else
        log_error "Smoke tests failed"
        return 1
    fi
}

# Main pipeline execution
main() {
    local start_time=$(date +%s)

    # Run stages
    run_tests || error_exit "Tests failed"

    local version=$(build_artifact)
    local image="$APP_NAME:$version"

    security_scan "$image" || error_exit "Security scan failed"

    local image_uri=$(push_to_registry "$version")

    deploy_to_environment "$image_uri" "$ENVIRONMENT" || {
        log_error "Deployment failed, rolling back"
        rollback_deployment "$ENVIRONMENT"
        error_exit "Deployment failed"
    }

    smoke_tests "$ENVIRONMENT" || {
        log_error "Smoke tests failed, rolling back"
        rollback_deployment "$ENVIRONMENT"
        error_exit "Smoke tests failed"
    }

    local end_time=$(date +%s)
    local duration=$((end_time - start_time))

    log_info "Pipeline completed successfully in ${duration}s"

    # Send notification
    send_slack_notification "$SLACK_WEBHOOK" \
        "Deployment of $APP_NAME:$version to $ENVIRONMENT completed successfully" \
        "good"
}

main
```

### 6. Monitoring and Alerting

```bash
#!/bin/bash

# CloudWatch metrics pusher
push_custom_metric() {
    local metric_name=$1
    local value=$2
    local namespace=${3:-"CustomMetrics"}
    local dimensions=${4:-""}

    local cmd="aws cloudwatch put-metric-data \
        --namespace '$namespace' \
        --metric-name '$metric_name' \
        --value $value \
        --timestamp $(date -u +%Y-%m-%dT%H:%M:%S)"

    if [ -n "$dimensions" ]; then
        cmd="$cmd --dimensions $dimensions"
    fi

    eval "$cmd"
}

# System metrics collector
collect_system_metrics() {
    local hostname=$(hostname)

    # CPU usage
    local cpu_usage=$(top -bn1 | grep "Cpu(s)" | awk '{print $2}' | cut -d'%' -f1)
    push_custom_metric "CPUUtilization" "$cpu_usage" "System" "Host=$hostname"

    # Memory usage
    local mem_usage=$(free | grep Mem | awk '{printf "%.2f", $3/$2 * 100}')
    push_custom_metric "MemoryUtilization" "$mem_usage" "System" "Host=$hostname"

    # Disk usage
    local disk_usage=$(df -h / | awk 'NR==2 {print $5}' | sed 's/%//')
    push_custom_metric "DiskUtilization" "$disk_usage" "System" "Host=$hostname"

    # Log analysis
    local error_count=$(grep -c "ERROR" /var/log/app/application.log || echo 0)
    push_custom_metric "ErrorCount" "$error_count" "Application" "Host=$hostname"
}

# Alert handler
check_and_alert() {
    local metric=$1
    local threshold=$2
    local current_value=$3

    if (( $(echo "$current_value > $threshold" | bc -l) )); then
        send_alert "$metric is above threshold: $current_value > $threshold"
    fi
}

# PagerDuty integration
send_pagerduty_alert() {
    local summary=$1
    local severity=${2:-"error"}
    local routing_key="$PAGERDUTY_ROUTING_KEY"

    local payload=$(cat <<EOF
{
  "routing_key": "$routing_key",
  "event_action": "trigger",
  "payload": {
    "summary": "$summary",
    "severity": "$severity",
    "source": "$(hostname)",
    "timestamp": "$(date -u +%Y-%m-%dT%H:%M:%S)"
  }
}
EOF
    )

    curl -X POST https://events.pagerduty.com/v2/enqueue \
        -H 'Content-Type: application/json' \
        -d "$payload"
}
```

---

## Best Practices & Security

### 1. Security Best Practices

```bash
#!/bin/bash

# NEVER hardcode credentials
# BAD:
# AWS_SECRET_KEY="abc123xyz789"

# GOOD: Use environment variables or secret managers
AWS_SECRET=$(aws secretsmanager get-secret-value \
    --secret-id "prod/database/password" \
    --query SecretString \
    --output text)

# Input validation
validate_input() {
    local input=$1

    # Allow only alphanumeric, dash, underscore
    if [[ ! $input =~ ^[a-zA-Z0-9_-]+$ ]]; then
        echo "Invalid input: $input" >&2
        return 1
    fi

    return 0
}

# Avoid command injection
# BAD:
# eval "aws s3 ls s3://$USER_INPUT"

# GOOD:
safe_s3_ls() {
    local bucket=$1
    validate_input "$bucket" || return 1
    aws s3 ls "s3://$bucket"
}

# Secure file permissions
create_secure_file() {
    local file=$1

    # Create with restricted permissions
    (umask 077 && touch "$file")

    # Write sensitive data
    echo "$SENSITIVE_DATA" > "$file"

    # Verify permissions
    local perms=$(stat -c %a "$file")
    if [ "$perms" != "600" ]; then
        echo "Warning: File permissions are not secure"
    fi
}

# Secure temp files
use_temp_file() {
    local temp_file=$(mktemp)
    trap "rm -f $temp_file" EXIT

    # Use temp file
    echo "data" > "$temp_file"
    process_data "$temp_file"

    # File is automatically removed on exit
}
```

### 2. Logging Best Practices

```bash
#!/bin/bash

# Structured logging
LOG_LEVEL=${LOG_LEVEL:-INFO}
LOG_FILE="/var/log/app/script.log"

log() {
    local level=$1
    shift
    local message="$@"
    local timestamp=$(date -u +"%Y-%m-%dT%H:%M:%SZ")

    # JSON formatted log
    local log_entry=$(cat <<EOF
{"timestamp":"$timestamp","level":"$level","message":"$message","script":"$0","pid":$$}
EOF
    )

    # Write to file and stdout
    echo "$log_entry" | tee -a "$LOG_FILE"

    # Send to CloudWatch Logs (if configured)
    if [ -n "$CLOUDWATCH_LOG_GROUP" ]; then
        aws logs put-log-events \
            --log-group-name "$CLOUDWATCH_LOG_GROUP" \
            --log-stream-name "$(hostname)" \
            --log-events timestamp=$(date +%s)000,message="$log_entry"
    fi
}

log_debug() { [ "$LOG_LEVEL" = "DEBUG" ] && log "DEBUG" "$@"; }
log_info() { log "INFO" "$@"; }
log_warn() { log "WARN" "$@"; }
log_error() { log "ERROR" "$@" >&2; }

# Usage
log_info "Starting deployment"
log_error "Failed to connect to database"
```

### 3. Performance Optimization

```bash
#!/bin/bash

# Avoid subshells when possible
# SLOW:
for i in $(seq 1 1000); do
    echo $i
done

# FAST:
for ((i=1; i<=1000; i++)); do
    echo $i
done

# Use built-ins instead of external commands
# SLOW:
if [ $(grep -c "pattern" file.txt) -gt 0 ]; then
    echo "Found"
fi

# FAST:
if grep -q "pattern" file.txt; then
    echo "Found"
fi

# Batch operations
# SLOW:
for file in *.log; do
    gzip "$file"
done

# FAST:
gzip *.log

# Read files efficiently
# SLOW:
while IFS= read -r line; do
    process_line "$line"
done < large_file.txt

# FAST: Process in chunks if possible
process_in_chunks() {
    local file=$1
    local chunk_size=1000

    awk -v chunk="$chunk_size" '
        {buffer[NR % chunk] = $0}
        NR % chunk == 0 {
            for (i=0; i<chunk; i++) print buffer[i]
        }
    ' "$file" | while IFS= read -r line; do
        process_line "$line"
    done
}
```

### 4. Code Organization

```bash
#!/bin/bash

# File: lib/common.sh
# Shared functions library

# Constants
readonly SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
readonly PROJECT_ROOT="$(dirname "$SCRIPT_DIR")"
readonly CONFIG_DIR="$PROJECT_ROOT/config"

# Load configuration
load_config() {
    local env=${1:-development}
    local config_file="$CONFIG_DIR/$env.conf"

    if [ -f "$config_file" ]; then
        source "$config_file"
    else
        echo "Config file not found: $config_file" >&2
        return 1
    fi
}

# Export functions
export -f load_config
```

```bash
#!/bin/bash

# File: deploy.sh
# Main deployment script

set -euo pipefail

# Load libraries
SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
source "$SCRIPT_DIR/lib/common.sh"
source "$SCRIPT_DIR/lib/aws.sh"
source "$SCRIPT_DIR/lib/docker.sh"

# Script-specific code
main() {
    load_config "$ENVIRONMENT"

    # Deployment logic
    build_and_push_image
    update_ecs_service
    verify_deployment
}

main "$@"
```

---

## Real-World Projects

### Project 1: Automated Backup System

```bash
#!/bin/bash

#############################################
# Automated Backup System
# Backs up databases, files, and Docker volumes
# to S3 with encryption and retention policy
#############################################

set -euo pipefail

# Configuration
BACKUP_DIR="/var/backups"
S3_BUCKET="my-backups-bucket"
RETENTION_DAYS=30
ENCRYPTION_KEY="alias/backup-encryption"

# Database backup
backup_database() {
    local db_name=$1
    local backup_file="$BACKUP_DIR/db-$db_name-$(date +%Y%m%d-%H%M%S).sql.gz"

    log_info "Backing up database: $db_name"

    # Create backup
    PGPASSWORD="$DB_PASSWORD" pg_dump \
        -h "$DB_HOST" \
        -U "$DB_USER" \
        -d "$db_name" | gzip > "$backup_file"

    # Upload to S3
    aws s3 cp "$backup_file" \
        "s3://$S3_BUCKET/databases/$(basename "$backup_file")" \
        --server-side-encryption aws:kms \
        --ssekms-key-id "$ENCRYPTION_KEY"

    # Clean up local file
    rm -f "$backup_file"

    log_info "Database backup completed: $db_name"
}

# File system backup
backup_directory() {
    local source_dir=$1
    local backup_name=$2
    local backup_file="$BACKUP_DIR/$backup_name-$(date +%Y%m%d-%H%M%S).tar.gz"

    log_info "Backing up directory: $source_dir"

    # Create compressed archive
    tar -czf "$backup_file" -C "$(dirname "$source_dir")" "$(basename "$source_dir")"

    # Upload to S3
    aws s3 cp "$backup_file" \
        "s3://$S3_BUCKET/files/$(basename "$backup_file")" \
        --server-side-encryption aws:kms \
        --ssekms-key-id "$ENCRYPTION_KEY"

    rm -f "$backup_file"

    log_info "Directory backup completed: $source_dir"
}

# Docker volume backup
backup_docker_volume() {
    local volume_name=$1
    local backup_file="$BACKUP_DIR/volume-$volume_name-$(date +%Y%m%d-%H%M%S).tar.gz"

    log_info "Backing up Docker volume: $volume_name"

    # Create backup using temporary container
    docker run --rm \
        -v "$volume_name:/volume" \
        -v "$BACKUP_DIR:/backup" \
        alpine \
        tar -czf "/backup/$(basename "$backup_file")" -C /volume .

    # Upload to S3
    aws s3 cp "$backup_file" \
        "s3://$S3_BUCKET/volumes/$(basename "$backup_file")" \
        --server-side-encryption aws:kms \
        --ssekms-key-id "$ENCRYPTION_KEY"

    rm -f "$backup_file"

    log_info "Volume backup completed: $volume_name"
}

# Cleanup old backups
cleanup_old_backups() {
    local prefix=$1

    log_info "Cleaning up backups older than $RETENTION_DAYS days"

    # Get list of old backups
    local cutoff_date=$(date -d "$RETENTION_DAYS days ago" +%Y-%m-%d)

    aws s3api list-objects-v2 \
        --bucket "$S3_BUCKET" \
        --prefix "$prefix/" \
        --query "Contents[?LastModified<'$cutoff_date'].Key" \
        --output text | while read -r key; do

        if [ -n "$key" ]; then
            log_info "Deleting old backup: $key"
            aws s3 rm "s3://$S3_BUCKET/$key"
        fi
    done
}

# Verify backup
verify_backup() {
    local s3_key=$1

    # Check if file exists in S3
    if aws s3 ls "s3://$S3_BUCKET/$s3_key" > /dev/null; then
        # Get file size
        local size=$(aws s3api head-object \
            --bucket "$S3_BUCKET" \
            --key "$s3_key" \
            --query ContentLength \
            --output text)

        if [ "$size" -gt 0 ]; then
            log_info "Backup verified: $s3_key (size: $size bytes)"
            return 0
        fi
    fi

    log_error "Backup verification failed: $s3_key"
    return 1
}

# Send backup report
send_backup_report() {
    local status=$1
    local details=$2

    local message=$(cat <<EOF
Backup Report - $(date)
Status: $status
Details:
$details

Hostname: $(hostname)
Backup Location: s3://$S3_BUCKET
EOF
    )

    # Send email via SES
    aws ses send-email \
        --from "backups@example.com" \
        --to "ops-team@example.com" \
        --subject "Backup Report - $status" \
        --text "$message"
}

# Main execution
main() {
    mkdir -p "$BACKUP_DIR"

    local report=""
    local status="SUCCESS"

    # Backup databases
    for db in production_app analytics_db; do
        if backup_database "$db"; then
            report="$report\n✓ Database: $db"
        else
            report="$report\n✗ Database: $db (FAILED)"
            status="FAILED"
        fi
    done

    # Backup directories
    for dir in /opt/app/data /etc/app; do
        if backup_directory "$dir" "$(basename "$dir")"; then
            report="$report\n✓ Directory: $dir"
        else
            report="$report\n✗ Directory: $dir (FAILED)"
            status="FAILED"
        fi
    done

    # Backup Docker volumes
    for volume in app_data logs; do
        if backup_docker_volume "$volume"; then
            report="$report\n✓ Volume: $volume"
        else
            report="$report\n✗ Volume: $volume (FAILED)"
            status="FAILED"
        fi
    done

    # Cleanup old backups
    for prefix in databases files volumes; do
        cleanup_old_backups "$prefix"
    done

    # Send report
    send_backup_report "$status" "$(echo -e "$report")"

    log_info "Backup process completed with status: $status"

    [ "$status" = "SUCCESS" ] && exit 0 || exit 1
}

# Source common functions
source /usr/local/lib/common.sh

main
```

### Project 2: Infrastructure Health Monitor

```bash
#!/bin/bash

#############################################
# Infrastructure Health Monitor
# Monitors EC2, RDS, ELB, and application health
# Sends alerts when issues detected
#############################################

set -euo pipefail

# Configuration
ALERT_EMAIL="ops@example.com"
SLACK_WEBHOOK="https://hooks.slack.com/services/YOUR/WEBHOOK/URL"
HEALTHCHECK_INTERVAL=60  # seconds

# Check EC2 instances
check_ec2_instances() {
    log_info "Checking EC2 instances"

    # Get all running instances
    local instances=$(aws ec2 describe-instances \
        --filters "Name=instance-state-name,Values=running" \
        --query 'Reservations[].Instances[].[InstanceId,Tags[?Key==`Name`].Value|[0]]' \
        --output text)

    while read -r instance_id name; do
        # Check instance status
        local status=$(aws ec2 describe-instance-status \
            --instance-ids "$instance_id" \
            --query 'InstanceStatuses[0].InstanceStatus.Status' \
            --output text)

        if [ "$status" != "ok" ]; then
            alert "EC2 instance $name ($instance_id) is not healthy: $status"
        fi

        # Check system status
        local system_status=$(aws ec2 describe-instance-status \
            --instance-ids "$instance_id" \
            --query 'InstanceStatuses[0].SystemStatus.Status' \
            --output text)

        if [ "$system_status" != "ok" ]; then
            alert "EC2 instance $name ($instance_id) has system issues: $system_status"
        fi

    done <<< "$instances"
}

# Check RDS instances
check_rds_instances() {
    log_info "Checking RDS instances"

    local instances=$(aws rds describe-db-instances \
        --query 'DBInstances[].[DBInstanceIdentifier,DBInstanceStatus]' \
        --output text)

    while read -r db_id status; do
        if [ "$status" != "available" ]; then
            alert "RDS instance $db_id is not available: $status"
        fi

        # Check CPU utilization
        local cpu=$(aws cloudwatch get-metric-statistics \
            --namespace AWS/RDS \
            --metric-name CPUUtilization \
            --dimensions Name=DBInstanceIdentifier,Value="$db_id" \
            --start-time "$(date -u -d '5 minutes ago' +%Y-%m-%dT%H:%M:%S)" \
            --end-time "$(date -u +%Y-%m-%dT%H:%M:%S)" \
            --period 300 \
            --statistics Average \
            --query 'Datapoints[0].Average' \
            --output text)

        if (( $(echo "$cpu > 80" | bc -l) )); then
            alert "RDS instance $db_id has high CPU: ${cpu}%"
        fi
    done <<< "$instances"
}

# Check Load Balancers
check_load_balancers() {
    log_info "Checking load balancers"

    # Application Load Balancers
    local albs=$(aws elbv2 describe-load-balancers \
        --query 'LoadBalancers[].[LoadBalancerName,LoadBalancerArn]' \
        --output text)

    while read -r lb_name lb_arn; do
        # Check target health
        local target_groups=$(aws elbv2 describe-target-groups \
            --load-balancer-arn "$lb_arn" \
            --query 'TargetGroups[].TargetGroupArn' \
            --output text)

        for tg_arn in $target_groups; do
            local unhealthy=$(aws elbv2 describe-target-health \
                --target-group-arn "$tg_arn" \
                --query 'TargetHealthDescriptions[?TargetHealth.State!=`healthy`]' \
                --output json | jq length)

            if [ "$unhealthy" -gt 0 ]; then
                alert "Load balancer $lb_name has $unhealthy unhealthy targets"
            fi
        done
    done <<< "$albs"
}

# Check application endpoints
check_application_endpoints() {
    log_info "Checking application endpoints"

    local endpoints=(
        "https://api.example.com/health"
        "https://web.example.com/health"
        "https://admin.example.com/health"
    )

    for endpoint in "${endpoints[@]}"; do
        local response_code=$(curl -s -o /dev/null -w "%{http_code}" "$endpoint" || echo "000")
        local response_time=$(curl -s -o /dev/null -w "%{time_total}" "$endpoint" || echo "0")

        if [ "$response_code" != "200" ]; then
            alert "Endpoint $endpoint returned $response_code"
        fi

        # Alert if response time > 2 seconds
        if (( $(echo "$response_time > 2" | bc -l) )); then
            alert "Endpoint $endpoint is slow: ${response_time}s"
        fi
    done
}

# Check disk space on all servers
check_disk_space() {
    log_info "Checking disk space"

    local threshold=80
    local servers=(
        "web-01.example.com"
        "web-02.example.com"
        "db-01.example.com"
    )

    for server in "${servers[@]}"; do
        local usage=$(ssh -o StrictHostKeyChecking=no "$server" \
            "df -h / | awk 'NR==2 {print \$5}' | sed 's/%//'")

        if [ "$usage" -ge "$threshold" ]; then
            alert "Server $server disk usage is at ${usage}%"
        fi
    done
}

# Check SSL certificates
check_ssl_certificates() {
    log_info "Checking SSL certificates"

    local domains=(
        "example.com"
        "api.example.com"
        "www.example.com"
    )

    for domain in "${domains[@]}"; do
        local expiry=$(echo | openssl s_client -servername "$domain" \
            -connect "$domain:443" 2>/dev/null | \
            openssl x509 -noout -enddate | cut -d= -f2)

        local expiry_epoch=$(date -d "$expiry" +%s)
        local now_epoch=$(date +%s)
        local days_until_expiry=$(( (expiry_epoch - now_epoch) / 86400 ))

        if [ "$days_until_expiry" -lt 30 ]; then
            alert "SSL certificate for $domain expires in $days_until_expiry days"
        fi
    done
}

# Alert function
alert() {
    local message=$1
    local severity=${2:-warning}

    log_warn "$message"

    # Send to Slack
    send_slack_notification "$SLACK_WEBHOOK" "$message" "danger"

    # Send email
    aws ses send-email \
        --from "alerts@example.com" \
        --to "$ALERT_EMAIL" \
        --subject "Infrastructure Alert: $severity" \
        --text "$message\n\nTime: $(date)\nHost: $(hostname)"

    # Send to PagerDuty if critical
    if [ "$severity" = "critical" ]; then
        send_pagerduty_alert "$message" "critical"
    fi
}

# Main monitoring loop
main() {
    log_info "Starting infrastructure health monitor"

    while true; do
        local start_time=$(date +%s)

        check_ec2_instances
        check_rds_instances
        check_load_balancers
        check_application_endpoints
        check_disk_space
        check_ssl_certificates

        local end_time=$(date +%s)
        local duration=$((end_time - start_time))

        log_info "Health check completed in ${duration}s"

        # Wait before next check
        sleep "$HEALTHCHECK_INTERVAL"
    done
}

# Source common functions
source /usr/local/lib/common.sh

main
```

### Project 3: Blue-Green Deployment Script

```bash
#!/bin/bash

#############################################
# Blue-Green Deployment Script
# Performs zero-downtime deployments using
# blue-green deployment strategy
#############################################

set -euo pipefail

# Configuration
ECS_CLUSTER="production"
SERVICE_NAME="web-api"
TARGET_GROUP_BLUE="tg-blue"
TARGET_GROUP_GREEN="tg-green"
LISTENER_ARN="arn:aws:elasticloadbalancing:region:account:listener/app/lb/xxx"

# Get current active environment
get_active_environment() {
    # Check which target group is receiving traffic
    local current_tg=$(aws elbv2 describe-rules \
        --listener-arn "$LISTENER_ARN" \
        --query 'Rules[?Priority==`1`].Actions[0].TargetGroupArn' \
        --output text)

    if [[ $current_tg == *"blue"* ]]; then
        echo "blue"
    else
        echo "green"
    fi
}

# Deploy to inactive environment
deploy_to_inactive() {
    local active=$1
    local inactive

    if [ "$active" = "blue" ]; then
        inactive="green"
    else
        inactive="blue"
    fi

    log_info "Active environment: $active"
    log_info "Deploying to inactive environment: $inactive"

    # Update ECS service in inactive environment
    local new_task_def=$(create_new_task_definition "$inactive")

    aws ecs update-service \
        --cluster "$ECS_CLUSTER" \
        --service "$SERVICE_NAME-$inactive" \
        --task-definition "$new_task_def" \
        --force-new-deployment

    log_info "Waiting for deployment to complete"
    aws ecs wait services-stable \
        --cluster "$ECS_CLUSTER" \
        --services "$SERVICE_NAME-$inactive"

    echo "$inactive"
}

# Run smoke tests
run_smoke_tests() {
    local environment=$1
    local target_group="tg-$environment"

    log_info "Running smoke tests against $environment environment"

    # Get target IPs
    local targets=$(aws elbv2 describe-target-health \
        --target-group-arn "$(get_target_group_arn "$target_group")" \
        --query 'TargetHealthDescriptions[?TargetHealth.State==`healthy`].Target.Id' \
        --output text)

    for target in $targets; do
        local ip=$(aws ec2 describe-instances \
            --instance-ids "$target" \
            --query 'Reservations[0].Instances[0].PrivateIpAddress' \
            --output text)

        # Health check
        if ! curl -sf "http://$ip:8080/health" > /dev/null; then
            log_error "Health check failed for $ip"
            return 1
        fi

        # API test
        local response=$(curl -s "http://$ip:8080/api/status")
        if ! echo "$response" | jq -e '.status == "ok"' > /dev/null; then
            log_error "API test failed for $ip"
            return 1
        fi
    done

    log_info "All smoke tests passed"
    return 0
}

# Switch traffic to new environment
switch_traffic() {
    local new_environment=$1
    local new_tg_arn=$(get_target_group_arn "tg-$new_environment")

    log_info "Switching traffic to $new_environment environment"

    # Update listener rule
    aws elbv2 modify-rule \
        --rule-arn "$(get_listener_rule_arn)" \
        --actions Type=forward,TargetGroupArn="$new_tg_arn"

    log_info "Traffic switched to $new_environment"
}

# Gradual traffic shift (canary deployment)
gradual_traffic_shift() {
    local old_env=$1
    local new_env=$2
    local old_tg_arn=$(get_target_group_arn "tg-$old_env")
    local new_tg_arn=$(get_target_group_arn "tg-$new_env")

    local weights=(10 25 50 75 100)

    for weight in "${weights[@]}"; do
        log_info "Shifting ${weight}% traffic to $new_env"

        local old_weight=$((100 - weight))

        aws elbv2 modify-rule \
            --rule-arn "$(get_listener_rule_arn)" \
            --actions Type=forward,ForwardConfig="{
                TargetGroups=[
                    {TargetGroupArn=$old_tg_arn,Weight=$old_weight},
                    {TargetGroupArn=$new_tg_arn,Weight=$weight}
                ]
            }"

        # Monitor for issues
        sleep 60

        if ! check_error_rate "$new_env"; then
            log_error "Error rate too high, rolling back"
            rollback "$old_env"
            return 1
        fi
    done

    log_info "Traffic shift completed"
}

# Check error rate
check_error_rate() {
    local environment=$1
    local threshold=5  # 5% error rate

    # Get metrics from CloudWatch
    local error_count=$(aws cloudwatch get-metric-statistics \
        --namespace "AWS/ApplicationELB" \
        --metric-name "HTTPCode_Target_5XX_Count" \
        --dimensions Name=TargetGroup,Value="$environment" \
        --start-time "$(date -u -d '5 minutes ago' +%Y-%m-%dT%H:%M:%S)" \
        --end-time "$(date -u +%Y-%m-%dT%H:%M:%S)" \
        --period 300 \
        --statistics Sum \
        --query 'Datapoints[0].Sum' \
        --output text)

    local request_count=$(aws cloudwatch get-metric-statistics \
        --namespace "AWS/ApplicationELB" \
        --metric-name "RequestCount" \
        --dimensions Name=TargetGroup,Value="$environment" \
        --start-time "$(date -u -d '5 minutes ago' +%Y-%m-%dT%H:%M:%S)" \
        --end-time "$(date -u +%Y-%m-%dT%H:%M:%S)" \
        --period 300 \
        --statistics Sum \
        --query 'Datapoints[0].Sum' \
        --output text)

    if [ "$request_count" -gt 0 ]; then
        local error_rate=$(echo "scale=2; $error_count / $request_count * 100" | bc)

        if (( $(echo "$error_rate > $threshold" | bc -l) )); then
            log_error "Error rate is ${error_rate}% (threshold: ${threshold}%)"
            return 1
        fi
    fi

    return 0
}

# Rollback to previous environment
rollback() {
    local previous_env=$1

    log_warn "Rolling back to $previous_env environment"

    switch_traffic "$previous_env"

    send_slack_notification "$SLACK_WEBHOOK" \
        "Deployment rolled back to $previous_env environment" \
        "warning"
}

# Helper functions
get_target_group_arn() {
    local tg_name=$1
    aws elbv2 describe-target-groups \
        --names "$tg_name" \
        --query 'TargetGroups[0].TargetGroupArn' \
        --output text
}

get_listener_rule_arn() {
    aws elbv2 describe-rules \
        --listener-arn "$LISTENER_ARN" \
        --query 'Rules[?Priority==`1`].RuleArn' \
        --output text
}

create_new_task_definition() {
    local environment=$1
    # Implementation depends on your setup
    echo "myapp-$environment:latest"
}

# Main deployment process
main() {
    local deployment_type=${1:-instant}  # instant or gradual

    log_info "Starting blue-green deployment"

    # Get current state
    local active_env=$(get_active_environment)

    # Deploy to inactive
    local new_env=$(deploy_to_inactive "$active_env")

    # Run smoke tests
    if ! run_smoke_tests "$new_env"; then
        log_error "Smoke tests failed, keeping current environment"
        exit 1
    fi

    # Switch traffic
    if [ "$deployment_type" = "gradual" ]; then
        gradual_traffic_shift "$active_env" "$new_env"
    else
        switch_traffic "$new_env"
    fi

    # Monitor for a period
    log_info "Monitoring new deployment for 5 minutes"
    sleep 300

    if ! check_error_rate "$new_env"; then
        rollback "$active_env"
        exit 1
    fi

    log_info "Deployment completed successfully"
    log_info "New active environment: $new_env"
    log_info "Old environment ($active_env) is still running for rollback if needed"

    send_slack_notification "$SLACK_WEBHOOK" \
        "Deployment completed successfully. New environment: $new_env" \
        "good"
}

# Source common functions
source /usr/local/lib/common.sh

main "$@"
```

---

## Quick Reference

### Common Patterns

```bash
# Check if command exists
if command -v docker &> /dev/null; then
    echo "Docker is installed"
fi

# Get script directory
SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"

# Parse JSON
echo '{"name":"value"}' | jq -r '.name'

# Timeout a command
timeout 30s long_running_command

# Run with timestamp
date +"%Y-%m-%d %H:%M:%S"

# Generate random string
openssl rand -hex 16

# URL encode
urlencode() {
    python3 -c "import urllib.parse; print(urllib.parse.quote('$1'))"
}

# Get public IP
curl -s https://api.ipify.org

# Check if running as root
if [ "$EUID" -ne 0 ]; then
    echo "Please run as root"
    exit 1
fi
```

### AWS CLI Common Commands

```bash
# EC2
aws ec2 describe-instances
aws ec2 start-instances --instance-ids i-xxx
aws ec2 stop-instances --instance-ids i-xxx

# S3
aws s3 ls s3://bucket/
aws s3 cp file.txt s3://bucket/
aws s3 sync ./dir s3://bucket/prefix

# ECS
aws ecs list-clusters
aws ecs list-services --cluster cluster-name
aws ecs describe-services --cluster cluster --services service

# RDS
aws rds describe-db-instances
aws rds create-db-snapshot --db-instance-id mydb --db-snapshot-id snapshot

# CloudWatch
aws cloudwatch get-metric-statistics --namespace AWS/EC2 --metric-name CPUUtilization

# Secrets Manager
aws secretsmanager get-secret-value --secret-id prod/db/password
```

---

## Resources and Next Steps

### Recommended Tools

- **shellcheck**: Bash script linter
- **shfmt**: Bash script formatter
- **bats**: Bash automated testing system
- **jq**: JSON processor
- **yq**: YAML processor
- **aws-cli**: AWS command line interface

### Further Learning

- Advanced Bash-Scripting Guide: <https://tldp.org/LDP/abs/html/>
- Google Shell Style Guide: <https://google.github.io/styleguide/shellguide.html>
- AWS CLI Documentation: <https://docs.aws.amazon.com/cli/>
- Docker Documentation: <https://docs.docker.com/>
- Kubernetes kubectl: <https://kubernetes.io/docs/reference/kubectl/>

### Practice Projects

1. Build a complete CI/CD pipeline
2. Create an automated disaster recovery system
3. Implement a log aggregation and analysis tool
4. Build a multi-cloud resource inventory system
5. Create an automated security compliance checker

---

## Conclusion

This guide has covered Bash scripting from beginner to advanced levels, with a focus on real-world cloud engineering scenarios. Remember:

1. **Start simple**: Master the basics before moving to advanced concepts
2. **Practice regularly**: Write scripts for your daily tasks
3. **Read others' code**: Learn from production scripts
4. **Test thoroughly**: Always test your scripts before running in production
5. **Document well**: Your future self will thank you
6. **Focus on security**: Never compromise on security practices
7. **Iterate and improve**: Refactor your scripts as you learn new patterns

Happy scripting!
