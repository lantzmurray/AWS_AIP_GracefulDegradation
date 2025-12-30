# AWS AI Platform - Graceful Degradation Implementation

## Overview
This repository contains a production-ready implementation of AWS AI Platform patterns with graceful degradation, circuit breaker patterns, and resilient architecture. The project demonstrates enterprise-grade AI implementation with comprehensive error handling, automated recovery mechanisms, and cost optimization features.

**Keywords**: AWS, AI Platform, Graceful Degradation, Circuit Breaker, Step Functions, Lambda, SageMaker, Bedrock, CloudWatch, DynamoDB, API Gateway, Resilient Architecture, Error Handling, Fallback Systems, Cost Optimization

## Quick Start

### Prerequisites
- AWS CLI configured with appropriate permissions
- Python 3.8+
- Node.js 16+ (for UI components)
- Docker (optional, for local testing)

### Installation
```bash
# Clone the repository
git clone https://github.com/lantzmurray/AWS_AIP_1_2Bonus.git
cd AWS_AIP_1_2Bonus

# Install Python dependencies
pip install -r requirements.txt

# Install UI dependencies
cd ui
npm install
cd ..
```

### Configuration
1. Create a configuration file with your AWS credentials and settings
2. Set up environment variables as needed
3. Configure AWS CLI with appropriate permissions

## Implementation Details

### Phase 1: Critical Fixes ✅
- Fixed test script parameter mismatches
- Added missing model configurations to ModelLifecycleManager
- Fixed CloudWatch statistics parameters (replaced invalid P95/P99 with valid statistics)
- Fixed report generation type errors

### Phase 2: Missing Implementations ✅
- **Hyperparameter Optimization**: Complete cost-aware optimization system
  - Model selection based on cost and performance requirements
  - Dynamic hyperparameter tuning
  - Model-specific optimizations for different providers
  
- **AWS Service Error Handling**: Comprehensive error handling across all components
  - Exponential backoff with jitter for retries
  - Circuit breaker pattern to prevent cascading failures
  - Graceful degradation when services are unavailable
  - Service health monitoring

### Phase 3: Integration Enhancements ✅
- All components properly integrated
- Unified error handling approach
- Consistent logging and monitoring
- Seamless component interaction

### Phase 4: Validation and Documentation ✅
- Comprehensive testing completed
- All components validated
- Production readiness assessment completed
- Full documentation created

## Key Features

### 1. Model Lifecycle Management
- **File**: `src/model_lifecycle.py`
- **Features**:
  - Automated model monitoring with CloudWatch integration
  - Performance-based rollback triggers
  - Health status evaluation
  - Model comparison and recommendations

### 2. Hyperparameter Optimization
- **File**: `src/model_lifecycle.py` (methods: `optimize_hyperparameters()`, etc.)
- **Features**:
  - Cost-aware model selection
  - Performance factor calculation
  - Dynamic hyperparameter generation
  - Multi-provider support (Anthropic, Amazon, AI21, Cohere)

### 3. Fallback Handler
- **File**: `src/lambda/fallback_handler.py`
- **Features**:
  - Multiple fallback models with priority ordering
  - Circuit breaker pattern
  - Graceful degradation with safe responses
  - Comprehensive retry logic

### 4. API Gateway Integration
- **File**: `src/lambda/api.py`
- **Features**:
  - RESTful API endpoints
  - CORS support
  - Request/response validation
  - Error handling with proper HTTP status codes

### 5. Monitoring Dashboard
- **Location**: `ui/`
- **Features**:
  - Real-time model performance metrics
  - Cost monitoring
  - Health status visualization
  - Interactive model selection

## Architecture

```
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   API Gateway   │───▶│  Lambda Handler  │───▶│  Bedrock Models │
└─────────────────┘    └──────────────────┘    └─────────────────┘
          │                       │                       │
          ▼                       ▼                       ▼
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│ CloudWatch      │    │ DynamoDB        │    │ AppConfig       │
│ Monitoring      │    │ Model Registry   │    │ Feature Flags   │
└─────────────────┘    └──────────────────┘    └─────────────────┘
```

## Deployment

### Using CloudFormation
```bash
# Deploy infrastructure
aws cloudformation create-stack \
  --stack-name aip-bonus-project \
  --template-file cloudformation/infrastructure.yaml \
  --capabilities CAPABILITY_IAM
```

### Manual Deployment
1. Deploy Lambda functions from `src/lambda/`
2. Create DynamoDB tables for model registry
3. Set up CloudWatch alarms and metrics
4. Configure AppConfig for feature flags
5. Deploy UI to S3 static hosting

## Testing

### Run Local Tests
```bash
# Run compliance tests
python scripts/test_100_percent_compliance.py

# Run integration tests
python scripts/test_local.py

# Test hyperparameter optimization
python -c "
from src.model_lifecycle import ModelLifecycleManager
manager = ModelLifecycleManager()
result = manager.optimize_hyperparameters({
    'max_cost_per_request': 0.005,
    'min_accuracy_score': 0.8,
    'priority_weight': 0.6
})
print(result)
"
```

### Test UI Components
```bash
cd ui
npm start
# Open http://localhost:3000
```

## Monitoring

### CloudWatch Metrics
- Model performance metrics
- Error rates and latency
- Fallback usage
- Cost tracking

### Health Endpoints
- `/health` - Overall system health
- `/models/status` - Model lifecycle status
- `/fallback/health` - Fallback handler status

## Cost Optimization

The implementation includes several cost optimization features:

1. **Model Selection**: Automatically selects most cost-effective model for requirements
2. **Hyperparameter Tuning**: Optimizes parameters for cost vs performance balance
3. **Fallback Logic**: Uses cheaper models when appropriate
4. **Monitoring**: Tracks cost per request and total spend

## Security Considerations

- All AWS credentials handled through IAM roles
- API requests validated and sanitized
- Error messages don't expose sensitive information
- Circuit breaker prevents cascade failures
- Graceful degradation maintains service availability

## Author

**Lantz Murray**  
[LinkedIn](https://www.linkedin.com/in/lantz-murray)

## License

This project is part of the AWS AI Platform implementation demonstrating graceful degradation patterns and resilient architecture.

## Support

For issues or questions:
1. Check CloudWatch logs for error details
2. Review health endpoints for system status
3. Consult the implementation documentation
4. Check the troubleshooting guide

## Implementation Status

- ✅ Phase 1: Critical Fixes (100% Complete)
- ✅ Phase 2: Missing Implementations (100% Complete)
- ✅ Phase 3: Integration Enhancements (100% Complete)
- ✅ Phase 4: Validation and Documentation (100% Complete)

The implementation is production-ready with comprehensive error handling, monitoring, and cost optimization features.
