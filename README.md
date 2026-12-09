# AI Customer Service Agent

## Project Overview

An AI-powered customer service agent developed using Python, Hugging Face, and the Smolagents framework. The agent retrieves product information, verifies inventory availability, calculates discounts, and generates customer-friendly responses through autonomous tool execution.

This project serves as a foundation for developing more advanced multi-agent AI systems.

## Project Objectives

- Understand the architecture and functionality of AI agents.
- Implement custom tools using Python.
- Integrate a Large Language Model (LLM).
- Execute multiple tools within a single workflow.
- Implement conditional reasoning and structured data handling.
- Improve agent reliability through prompt engineering.
- Identify and troubleshoot model execution errors.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Smolagents | AI agent framework |
| Hugging Face | Pretrained model ecosystem |
| Qwen2.5-Coder-3B-Instruct | Large Language Model |
| Transformers | Local model inference |
| PyTorch | Deep learning backend |
| Accelerate | Model execution support |
| Google Colab | Development environment |
| CUDA | GPU acceleration |

## System Architecture

The system uses a single AI agent equipped with two custom tools.

**Execution workflow:**

1. The customer submits a request.
2. The LLM interprets the request.
3. The agent selects the appropriate tools.
4. The inventory tool retrieves product information.
5. The agent evaluates stock availability.
6. The discount tool calculates the final price.
7. The agent generates a customer-friendly response.

## Custom Tools

### Inventory Tool — `check_inventory()`

Retrieves product prices and stock availability from a simulated inventory catalog.

| Product | Price | Stock |
|---|---:|---:|
| Laptop | $1,800 | 4 |
| Keyboard | $185 | 15 |
| Monitor | $300 | 0 |

Features:

- Case-insensitive product lookup.
- Structured dictionary output.
- Product availability retrieval.
- Product-not-found handling.

### Discount Tool — `calculate_discount()`

Calculates the final price and savings based on the original price and discount percentage.

**Calculation:**

- Savings = Original Price × Discount Percentage / 100
- Final Price = Original Price − Savings

Returns a dictionary containing:

- `final_price`
- `savings`

## AI Agent Configuration

The project uses the Smolagents `CodeAgent` class with the `TransformersModel` backend.

The agent is configured with:

- Two custom tools.
- Qwen2.5-Coder-3B-Instruct.
- A maximum of three execution steps.
- Local model inference within Google Colab.

Local inference was selected after the initial hosted inference approach encountered payment restrictions.

## Prompt Engineering

The prompt was progressively optimized to improve model reliability.

Implemented techniques:

- Role definition.
- Task decomposition.
- Explicit tool instructions.
- Structured output handling.
- Conditional reasoning.
- Execution constraints.
- Hallucination prevention instructions.
- Customer-friendly response generation.

These improvements reduced incorrect tool usage and unnecessary execution attempts.

## Testing and Validation

### Individual Tool Testing

Both custom tools were independently tested before integration.

### Multi-Tool Integration Test

**Customer request:**

Purchase two laptops with a 15% discount.

**Results:**

| Metric | Result |
|---|---:|
| Available inventory | 4 |
| Requested quantity | 2 |
| Subtotal | $3,600 |
| Discount | 15% |
| Total savings | $540 |
| Final price | $3,060 |
| Execution steps | 1 |
| Execution time | 23.48 seconds |

The agent successfully retrieved inventory information, evaluated stock availability, executed the discount tool, extracted structured outputs, and generated the correct response.

## Challenges and Solutions

| Challenge | Solution |
|---|---|
| Hugging Face HTTP 402 error | Switched to local model inference |
| Missing function return value | Implemented calculation and return logic |
| Inconsistent tool outputs | Standardized outputs using dictionaries |
| Dictionary TypeError | Improved tool documentation and prompt instructions |
| Model hallucinations | Restricted the agent to existing tools and inventory data |
| CUDA out-of-memory error | Restarted the runtime and limited execution steps |
| Repeated execution failures | Applied structured prompt engineering |

## Installation

Install the required dependencies:

```bash
pip install "smolagents[transformers]" accelerate
```

## Getting Started

1. Open `dummy_agent.ipynb` in Google Colab.
2. Enable a GPU runtime.
3. Install the required dependencies.
4. Execute the notebook cells sequentially.
5. Initialize the model and custom tools.
6. Run the customer service agent query.

## Security Practices

- Store authentication tokens in Google Colab Secrets when required.
- Avoid hardcoding credentials.
- Never expose authentication tokens in notebook outputs or repositories.
- Restrict agent instructions to authorized tools.

## Current Limitations

- Uses simulated inventory rather than a production database.
- Does not process actual purchases or payments.
- Does not persist inventory changes.
- Model reliability depends on prompt clarity.
- GPU memory constraints may affect execution.
- Edge cases and invalid discount inputs require additional testing.
- Explicit arithmetic verification was not executed in the successful integration test.

## Future Improvements

- Multi-agent architecture.
- Specialized inventory and pricing agents.
- Agent-to-agent communication.
- Supervisor agent.
- Database integration.
- Input validation and exception handling.
- Retrieval-Augmented Generation (RAG).
- Automated agent evaluation.
- API integration.
- Production deployment.

## Technical Skills Demonstrated

- Artificial Intelligence
- Agentic AI
- Large Language Models
- Prompt Engineering
- Tool Calling
- Multi-Tool Orchestration
- Conditional Reasoning
- Structured Data Handling
- Model Inference
- Python Programming
- Debugging and Error Handling
- GPU-Accelerated Computing

## Project Status

**Functional prototype — core multi-tool workflow successfully validated.**

## Author

Lariza Amoros

Data Science | Machine Learning | Applied Artificial Intelligence

Developed as part of the Terminal 34 Data Science program.
