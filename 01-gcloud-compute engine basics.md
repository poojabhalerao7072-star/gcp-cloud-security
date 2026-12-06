# Day 01 – Google Cloud CLI (gcloud) Basics

## 1. Introduction

Google Cloud CLI is a command-line tool used to manage Google Cloud resources such as projects, virtual machines, and cloud infrastructure.

## 2. Basic Commands

| Command | Description |
|---|---|
| `gcloud -h` | Shows help |
| `gcloud --help` | Shows detailed help |
| `gcloud config list` | Displays current configuration |
| `gcloud config list --all` | Displays all configuration properties |
| `gcloud auth list` | Shows authenticated accounts |
| `gcloud projects list` | Lists available projects |
| `gcloud components list` | Lists installed components |

## 3. Project Configuration

```bash
gcloud config set project PROJECT_ID
gcloud config set compute/region REGION
gcloud config set compute/zone ZONE

gcloud config get-value project
gcloud config get-value compute/region
gcloud config get-value compute/zone
```

**Command Description:**
- `set project` – Sets the active GCP project.
- `set compute/region` – Sets the default region.
- `set compute/zone` – Sets the default zone.
- `get-value` – Retrieves the configured value.

**Important Concepts:**
- **Project ID:** Identifies your GCP project.
- **Region:** Geographical location where resources can be deployed.
- **Zone:** Specific location within a region.

## 4. Environment Variables

```bash
export PROJECT_ID=$(gcloud config get-value project)
export ZONE=$(gcloud config get-value compute/zone)

echo $PROJECT_ID
echo $ZONE
```

**Command Description:**
- `export` – Creates an environment variable.
- `$( )` – Executes a command and captures its output.
- `$` – Accesses a variable's value.
- `echo` – Displays a value.

**Key Difference:**
- `gcloud config set` – Saves a value in gcloud configuration.
- `export` – Stores a value in a shell environment variable for reuse.

## 5. Compute Engine – VM Commands

| Command | Description |
|---|---|
| `gcloud compute instances list` | Lists VM instances |
| `gcloud compute instances create VM_NAME` | Creates a VM |
| `gcloud compute instances describe VM_NAME --zone=ZONE` | Displays VM details |
| `gcloud compute instances start VM_NAME --zone=ZONE` | Starts a VM |
| `gcloud compute instances stop VM_NAME --zone=ZONE` | Stops a VM |
| `gcloud compute instances delete VM_NAME --zone=ZONE` | Deletes a VM |
| `gcloud compute instances add-tags VM_NAME --tags=TAG --zone=ZONE` | Adds network tags |
| `gcloud compute ssh VM_NAME --zone=ZONE` | Connects to a VM using SSH |

**Important Concepts:**
- **VM:** Virtual Machine, a virtual computer running on a physical server.
- **Instance:** A VM created in Google Cloud.
- **OS:** Operating System, such as Linux or Windows, running inside a VM.

**Important Flags:**
- `--zone` – Specifies the VM zone.
- `--machine-type` – Specifies VM size and resources.
- `--tags` – Adds network tags.
- `--project` – Specifies project ID.

### Example: Create a VM

```bash
gcloud compute instances create my-vm \
--machine-type=e2-medium \
--zone=us-east1-c
```

## 6. Filtering and Formatting

```bash
# Filter VM by name
gcloud compute instances list --filter="name=my-vm"

# Display selected information
gcloud compute instances list --format="table(name,zone,status)"

# Display only five results
gcloud compute instances list --limit=5

# Sort results by name
gcloud compute instances list --sort-by=name
```

**Important Flags:**
- `--filter` – Filters resources based on conditions.
- `--format` – Changes output format.
- `--limit` – Limits the number of results.
- `--sort-by` – Sorts displayed results.

## 7. Key Learnings

- Learned basic Google Cloud CLI commands.
- Practised project, region, and zone configuration.
- Understood environment variables.
- Explored Compute Engine VM management.
- Learned filtering and formatting of cloud resources.

**Practice Environment:** Google Cloud Shell

**Next Topic:** Cloud Logging and Firewall Rules.
