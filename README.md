# Navidrome Helm Chart

A Helm chart for deploying [Navidrome](https://www.navidrome.org/) on Kubernetes. Navidrome is a modern music server and streamer compatible with Subsonic/Airsonic.

## Features

- **StatefulSet deployment** for stable network identity and persistent storage
- **Plugin support** with automatic download for:
  - [Apple Music plugin](https://github.com/navidrome/apple-music-plugin)
  - [ND-Lyrics plugin](https://github.com/J0R6IT0/navidrome-lyrics-plugin)
- **Prometheus monitoring** via ServiceMonitor
- **Persistent storage** with customizable storage class
- **Ingress support** for external access
- **Extra volumes** for mounting music libraries (NFS, etc.)
- **Security hardened** with non-root container and read-only filesystem

## Prerequisites

- Kubernetes 1.20+
- Helm 3.0+
- Persistent volume provisioner (if persistence is enabled)
- Prometheus Operator (if monitoring is enabled)

## Installation

### From local chart

```bash
helm install navidrome ./helm-navidrome -n <namespace>
```

### With custom values

```bash
helm install navidrome ./helm-navidrome -n <namespace> -f my-values.yaml
```

## Configuration

### Basic Configuration

| Parameter | Description | Default |
|-----------|-------------|---------|
| `replicaCount` | Number of replicas | `1` |
| `image.repository` | Container image repository | `deluan/navidrome` |
| `image.pullPolicy` | Image pull policy | `IfNotPresent` |
| `image.tag` | Image tag (overrides appVersion) | `""` |
| `nameOverride` | Override chart name | `""` |
| `fullnameOverride` | Override full name | `""` |

### Persistence

| Parameter | Description | Default |
|-----------|-------------|---------|
| `persistence.enabled` | Enable persistent storage | `true` |
| `persistence.size` | PVC size | `1Gi` |
| `persistence.accessModes` | PVC access modes | `["ReadWriteOnce"]` |
| `persistence.storageClass` | Storage class name | `""` |

### Service

| Parameter | Description | Default |
|-----------|-------------|---------|
| `service.type` | Service type | `ClusterIP` |
| `service.port` | Service port | `4533` |

### Ingress

| Parameter | Description | Default |
|-----------|-------------|---------|
| `ingress.enabled` | Enable ingress | `false` |
| `ingress.className` | Ingress class name | `""` |
| `ingress.annotations` | Ingress annotations | `{}` |
| `ingress.hosts` | Ingress hosts configuration | See values.yaml |
| `ingress.tls` | TLS configuration | `[]` |

### Monitoring

| Parameter | Description | Default |
|-----------|-------------|---------|
| `monitoring.enabled` | Enable Prometheus ServiceMonitor | `false` |
| `monitoring.serviceMonitorNamespace` | Namespace for ServiceMonitor | `""` |

### Plugins

| Parameter | Description | Default |
|-----------|-------------|---------|
| `plugins.apple-music.enabled` | Enable Apple Music plugin | `false` |
| `plugins.apple-music.version` | Apple Music plugin version | `v0.2.0` |
| `plugins.nd-lyrics.enabled` | Enable ND-Lyrics plugin | `false` |
| `plugins.nd-lyrics.version` | ND-Lyrics plugin version | `v5.0.1` |

### Extra Volumes & Volume Mounts

Use `extraVolumes` and `extraVolumeMounts` to mount your music library:

```yaml
extraVolumes:
  - name: music-volume
    nfs:
      path: /volume2/music/Music
      server: 192.168.2.183

extraVolumeMounts:
  - name: music-volume
    mountPath: /music
```

### Environment Variables

Configure Navidrome using `extraEnv`:

```yaml
extraEnv:
  - name: ND_LOGLEVEL
    value: "info"
  - name: ND_SCANSCHEDULE
    value: "0 16 * * *"
  - name: TZ
    value: "Asia/Shanghai"
```

See [Navidrome documentation](https://www.navidrome.org/docs/configuration/) for all available options.

### Security Context

| Parameter | Description | Default |
|-----------|-------------|---------|
| `securityContext.readOnlyRootFilesystem` | Read-only root filesystem | `true` |
| `securityContext.runAsNonRoot` | Run as non-root user | `true` |
| `securityContext.runAsUser` | User ID | `1000` |
| `securityContext.runAsGroup` | Group ID | `1000` |
| `securityContext.fsGroup` | Filesystem group | `1000` |

### Resources

| Parameter | Description | Default |
|-----------|-------------|---------|
| `resources.limits.cpu` | CPU limit | Not set |
| `resources.limits.memory` | Memory limit | Not set |
| `resources.requests.cpu` | CPU request | Not set |
| `resources.requests.memory` | Memory request | Not set |

### Autoscaling

| Parameter | Description | Default |
|-----------|-------------|---------|
| `autoscaling.enabled` | Enable HPA | `false` |
| `autoscaling.minReplicas` | Minimum replicas | `1` |
| `autoscaling.maxReplicas` | Maximum replicas | `10` |
| `autoscaling.targetCPUUtilizationPercentage` | CPU target | `80` |

### Service Account

| Parameter | Description | Default |
|-----------|-------------|---------|
| `serviceAccount.create` | Create service account | `true` |
| `serviceAccount.annotations` | Service account annotations | `{}` |
| `serviceAccount.name` | Service account name | `""` |

## Example Values File

```yaml
# Basic configuration with music library mounted via NFS
replicaCount: 1

persistence:
  enabled: true
  size: 1Gi
  storageClass: standard

service:
  type: ClusterIP
  port: 4533

ingress:
  enabled: true
  className: nginx
  hosts:
    - host: navidrome.example.com
      paths:
        - path: /
          pathType: Prefix

# Mount your music library
extraVolumes:
  - name: music-volume
    nfs:
      path: /music
      server: nfs-server.example.com
  - name: tmp-volume
    emptyDir: {}

extraVolumeMounts:
  - name: music-volume
    mountPath: /music
  - name: tmp-volume
    mountPath: /tmp

# Configure Navidrome environment
extraEnv:
  - name: ND_SCANSCHEDULE
    value: "1h"
  - name: ND_LOGLEVEL
    value: "info"
  - name: TZ
    value: "UTC"

# Enable plugins
plugins:
  apple-music:
    enabled: true
    version: "v0.2.0"
  nd-lyrics:
    enabled: true
    version: "v5.0.1"

# Set resource limits
resources:
  limits:
    cpu: 1
    memory: 256Mi
  requests:
    cpu: 100m
    memory: 64Mi

# Enable Prometheus monitoring
monitoring:
  enabled: true
  serviceMonitorNamespace: monitoring
```

## Upgrading

```bash
helm upgrade navidrome ./helm-navidrome -n <namespace>
```

## Uninstallation

```bash
helm uninstall navidrome -n <namespace>
```

Note: PVCs are not automatically deleted. To remove them:

```bash
kubectl delete pvc -l app.kubernetes.io/name=navidrome -n <namespace>
```

## Contributing

Feel free to submit issues and pull requests.

## License

This chart is released under the MIT License.