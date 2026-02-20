<p align="center"><a href="https://ai.symfony.com" target="_blank">
    <img src="logo.svg" alt="Symfony AI Logo" width="300">
</a></p>

Symfony AI is a set of components that integrate AI capabilities into PHP applications.

## Components & Bundles

Symfony AI consists of several lower and higher level **components** and the respective integration **bundles**:

* **Components**
  * **[Agent](src/agent/README.md)**: Framework for building AI agents that can interact with users and perform tasks.
  * **[Chat](src/chat/README.md)**: A unified interface to send messages to agents and store long-term context.
  * **[Mate](src/mate/README.md)**: MCP development server enabling AI assistants to interact with PHP applications through standardized tools.
  * **[Platform](src/platform/README.md)**: A unified interface to various AI platforms like OpenAI, Anthropic, Azure, Gemini, VertexAI, and more.
  * **[Store](src/store/README.md)**: Data storage abstraction with indexing and retrieval for AI applications.
* **Bundles**
  * **[AI Bundle](src/ai-bundle/README.md)**: Symfony integration for AI Platform, Store and Agent components.
  * **[MCP Bundle](src/mcp-bundle/README.md)**: Symfony integration for official MCP SDK, allowing them to act as MCP servers or clients.

## Getting Started Locally

### Prerequisites

Before running anything in this repository, make sure you have the following installed:

* [PHP >= 8.4](https://www.php.net/downloads.php)
* [Composer](https://getcomposer.org/download/)
* [Git](https://git-scm.com/)
* [Docker](https://www.docker.com/) with [Docker Compose Plugin](https://docs.docker.com/compose/) *(required for the demo and some store examples)*
* [Symfony CLI](https://symfony.com/download) *(required for the demo)*

### 1. Clone the Repository

```shell
git clone https://github.com/symfony/ai.git
cd ai
```

### 2. Running the Examples

The [examples](./examples) directory contains standalone PHP scripts that demonstrate each component.

```shell
cd examples
composer install

# Copy the env template and add your API keys
cp .env .env.local
# Edit .env.local and set, e.g., OPENAI_API_KEY=sk-...

# Run any example directly
php openai/chat.php

# Run with verbose output to see HTTP and tool calls
php openai/toolcall-stream.php -vvv
```

See the [examples README](./examples/README.md) for the full list of options, including running examples in parallel with the example runner.

### 3. Running the Demo Application

The [demo](./demo) is a full Symfony web application that shows all components working together.

```shell
cd demo
composer install
docker compose up -d        # starts ChromaDB and other services

# Add your OpenAI API key
echo "OPENAI_API_KEY='sk-...'" > .env.local

symfony serve -d            # starts the local web server
```

Open <https://localhost:8000> in your browser (the Symfony CLI uses a self-signed certificate by default; accept the browser warning if prompted, or use `http://localhost:8000` if you started the server without TLS).

Initialize the vector store (required for the RAG chatbot scenario):

```shell
symfony console ai:store:index blog -vv
```

See the [demo README](./demo/README.md) for more details on configuration and available scenarios.

### 4. Running the Component Tests

Each component lives in `src/<component>/` and has its own test suite:

```shell
# Install root development tools (PHP CS Fixer, PHPStan, etc.)
composer install

# Run tests for a specific component (each command is independent)
(cd src/platform  && composer install && vendor/bin/phpunit)
(cd src/agent     && composer install && vendor/bin/phpunit)
(cd src/ai-bundle && composer install && vendor/bin/phpunit)

# Fix code style from the repository root
vendor/bin/php-cs-fixer fix
```

## Examples & Demo

To get started with Symfony AI, you can either check out the [examples](./examples) to see how to use the
components in smaller snippets, or you can run the [demo application](./demo) to see the components work together in a
full Symfony web application.

## Resources

* [Documentation](https://symfony.com/doc/current/ai/index.html)
* [Website](https://ai.symfony.com)

## Sponsor

Help Symfony by [sponsoring](https://symfony.com/sponsor) its development!

## Contributing

Thank you for considering contributing to Symfony AI! You can find the [contribution guide here](CONTRIBUTING.md).
