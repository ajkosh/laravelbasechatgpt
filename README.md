# laravelbasechatgpt

A Laravel starter project that integrates ChatGPT/OpenAI for chat/AI features. (Replace this with a more detailed project description.)

## Requirements
- PHP 8.x
- Composer
- Node.js & npm (if frontend assets)
- Laravel 9/10 (adjust to your project)

## Installation
1. Clone the repository:
   git clone https://github.com/ajkosh/laravelbasechatgpt.git
2. Change into the project directory:
   cd laravelbasechatgpt
3. Install PHP dependencies:
   composer install
4. Copy environment file and set values:
   cp .env.example .env
   Edit .env and set database and API keys as needed.
5. Generate application key:
   php artisan key:generate
6. Run migrations (if applicable):
   php artisan migrate
7. Install frontend dependencies and build (if applicable):
   npm install
   npm run dev

## Configuration
- Set your OpenAI / ChatGPT API key in .env:
  OPENAI_API_KEY=your_api_key_here
- Add any other relevant environment variables (model, endpoint, etc.)

## Usage
Start the local development server:
php artisan serve

Open your browser at http://127.0.0.1:8000 and use the provided chat endpoints or UI.

## Contributing
Contributions welcome. Please open issues or pull requests.

## License
MIT — change if you prefer another license.
