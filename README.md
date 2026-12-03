# psycopg2 AWS Lambda layers builder

AWS Lambda layer for psycopg2

## Build

### For Python 3.15

```bash
make PYTHON=3.15 ARCH=arm64  # or ARCH=x86_64
```

## Creating a layer

<https://docs.aws.amazon.com/lambda/latest/dg/configuration-layers.html#configuration-layers-create>

```bash
aws lambda publish-layer-version \
    --layer-name psycopg2-2.9.13-python3.15-arm64 \
    --zip-file fileb://psycopg2-2.9.13-python3.15-arm64.zip \
    --compatible-runtimes python3.15
```

## Testing on AWS Lambda

```python
import psycopg2

def handler(event, context):
    return psycopg2.__version__
```
