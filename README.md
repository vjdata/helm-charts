# Package the chart
helm package redis-stack -d .deploy

# Generate index.yaml
helm repo index .deploy --url https://vjdata.github.io/helm-charts

# Move the tgz file into /docs
# Move the index.yaml into /docs/redis-stack