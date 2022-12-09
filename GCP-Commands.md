Create cluster1:
```
gcloud beta container --project "devspace1" clusters create "cluster1" --zone "us-central1-c" --no-enable-basic-auth --cluster-version "1.24.7-gke.900" --release-channel "regular" --machine-type "n2d-custom-2-4096" --image-type "COS_CONTAINERD" --disk-type "pd-balanced" --disk-size "24" --metadata disable-legacy-endpoints=true --scopes "https://www.googleapis.com/auth/devstorage.read_only","https://www.googleapis.com/auth/logging.write","https://www.googleapis.com/auth/monitoring","https://www.googleapis.com/auth/servicecontrol","https://www.googleapis.com/auth/service.management.readonly","https://www.googleapis.com/auth/trace.append" --max-pods-per-node "110" --num-nodes "1" --logging=SYSTEM,WORKLOAD --monitoring=SYSTEM --enable-ip-alias --network "projects/devspace1/global/networks/network1" --subnetwork "projects/devspace1/regions/us-central1/subnetworks/network1" --no-enable-intra-node-visibility --default-max-pods-per-node "110" --enable-autoscaling --min-nodes "0" --max-nodes "1" --enable-dataplane-v2 --no-enable-master-authorized-networks --addons HorizontalPodAutoscaling,HttpLoadBalancing,GcePersistentDiskCsiDriver --enable-autoupgrade --enable-autorepair --max-surge-upgrade 0 --max-unavailable-upgrade 1 --maintenance-window-start "2022-12-08T05:00:00Z" --maintenance-window-end "2022-12-08T09:00:00Z" --maintenance-window-recurrence "FREQ=WEEKLY;BYDAY=MO,TU,WE,TH,FR,SA,SU" --enable-autoprovisioning --min-cpu 1 --max-cpu 2 --min-memory 1 --max-memory 4 --autoprovisioning-locations=us-central1-c --enable-autoprovisioning-autorepair --enable-autoprovisioning-autoupgrade --autoprovisioning-max-surge-upgrade 0 --autoprovisioning-max-unavailable-upgrade 1 --autoscaling-profile optimize-utilization --enable-vertical-pod-autoscaling --resource-usage-bigquery-dataset "gke_cluster1" --enable-resource-consumption-metering --enable-shielded-nodes --enable-image-streaming --node-locations "us-central1-c"
```
```json
POST https://container.googleapis.com/v1beta1/projects/devspace1/zones/us-central1-c/clusters
{
  "cluster": {
    "name": "cluster1",
    "masterAuth": {
      "clientCertificateConfig": {}
    },
    "network": "projects/devspace1/global/networks/network1",
    "addonsConfig": {
      "httpLoadBalancing": {},
      "horizontalPodAutoscaling": {},
      "kubernetesDashboard": {
        "disabled": true
      },
      "dnsCacheConfig": {},
      "gcePersistentDiskCsiDriverConfig": {
        "enabled": true
      }
    },
    "subnetwork": "projects/devspace1/regions/us-central1/subnetworks/network1",
    "nodePools": [
      {
        "name": "pool1",
        "config": {
          "machineType": "n2d-custom-2-4096",
          "diskSizeGb": 24,
          "oauthScopes": [
            "https://www.googleapis.com/auth/devstorage.read_only",
            "https://www.googleapis.com/auth/logging.write",
            "https://www.googleapis.com/auth/monitoring",
            "https://www.googleapis.com/auth/servicecontrol",
            "https://www.googleapis.com/auth/service.management.readonly",
            "https://www.googleapis.com/auth/trace.append"
          ],
          "metadata": {
            "disable-legacy-endpoints": "true"
          },
          "imageType": "COS_CONTAINERD",
          "diskType": "pd-balanced",
          "shieldedInstanceConfig": {
            "enableIntegrityMonitoring": true
          }
        },
        "initialNodeCount": 1,
        "autoscaling": {
          "enabled": true,
          "maxNodeCount": 1
        },
        "management": {
          "autoUpgrade": true,
          "autoRepair": true
        },
        "maxPodsConstraint": {
          "maxPodsPerNode": "110"
        },
        "networkConfig": {},
        "upgradeSettings": {
          "maxUnavailable": 1,
          "strategy": "SURGE"
        },
        "placementPolicy": {
          "type": "COMPACT"
        }
      }
    ],
    "locations": [
      "us-central1-c"
    ],
    "networkPolicy": {},
    "ipAllocationPolicy": {
      "useIpAliases": true
    },
    "masterAuthorizedNetworksConfig": {},
    "maintenancePolicy": {
      "window": {
        "recurringWindow": {
          "window": {
            "startTime": "2022-12-08T05:00:00Z",
            "endTime": "2022-12-08T09:00:00Z"
          },
          "recurrence": "FREQ=WEEKLY;BYDAY=MO,TU,WE,TH,FR,SA,SU"
        }
      }
    },
    "binaryAuthorization": {
      "evaluationMode": "DISABLED"
    },
    "autoscaling": {
      "enableNodeAutoprovisioning": true,
      "resourceLimits": [
        {
          "resourceType": "cpu",
          "minimum": "1",
          "maximum": "2"
        },
        {
          "resourceType": "memory",
          "minimum": "1",
          "maximum": "4"
        }
      ],
      "autoscalingProfile": "OPTIMIZE_UTILIZATION",
      "autoprovisioningNodePoolDefaults": {
        "upgradeSettings": {
          "maxUnavailable": 1,
          "strategy": "SURGE"
        },
        "management": {
          "autoUpgrade": true,
          "autoRepair": true
        },
        "minCpuPlatform": "Automatic",
        "diskSizeGb": 100,
        "shieldedInstanceConfig": {
          "enableIntegrityMonitoring": true
        }
      },
      "autoprovisioningLocations": [
        "us-central1-c"
      ]
    },
    "networkConfig": {
      "datapathProvider": "ADVANCED_DATAPATH"
    },
    "defaultMaxPodsConstraint": {
      "maxPodsPerNode": "110"
    },
    "resourceUsageExportConfig": {
      "bigqueryDestination": {
        "datasetId": "gke_cluster1"
      },
      "consumptionMeteringConfig": {
        "enabled": true
      }
    },
    "authenticatorGroupsConfig": {},
    "databaseEncryption": {
      "state": "DECRYPTED"
    },
    "verticalPodAutoscaling": {
      "enabled": true
    },
    "shieldedNodes": {
      "enabled": true
    },
    "releaseChannel": {
      "channel": "REGULAR"
    },
    "costManagementConfig": {
      "enabled": true
    },
    "notificationConfig": {
      "pubsub": {}
    },
    "initialClusterVersion": "1.24.7-gke.900",
    "location": "us-central1-c",
    "nodePoolDefaults": {
      "nodeConfigDefaults": {
        "gcfsConfig": {
          "enabled": true
        }
      }
    },
    "loggingConfig": {
      "componentConfig": {
        "enableComponents": [
          "SYSTEM_COMPONENTS",
          "WORKLOADS"
        ]
      }
    },
    "monitoringConfig": {
      "componentConfig": {
        "enableComponents": [
          "SYSTEM_COMPONENTS"
        ]
      }
    }
  }
}
```