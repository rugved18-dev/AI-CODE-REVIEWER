A comprehensive web-based debugging and code visualization platform that helps developers understand, debug, and optimize their code through interactive visualizations and intelligent analysis.

## Features

- **🔍 Step-by-Step Debugging**: Execute code line-by-line with variable inspection and state tracking
- **📊 Algorithm Visualization**: Visual representation of algorithm execution with interactive controls
- **📈 Complexity Analysis**: Automatic time and space complexity analysis for your code
- **🏗️ Code Structure Visualization**: Visual breakdown of code structure and dependencies
- **🎮 Coding Challenges**: Interactive challenges to practice debugging and optimization
- **💾 Code Snippets**: Save, manage, and reuse code snippets with version history
- **🌙 Theme Support**: Light and dark theme options for comfortable viewing
- **📝 JSON Parser**: Built-in JSON validation and parsing utilities
- **🚀 Multiple Languages**: Support for multiple programming languages

## Tech Stack

- **Frontend**: Next.js, React, Tailwind CSS
- **Backend**: Node.js with Express-style API routes
- **Database**: MongoDB for storing user data, challenges, and code snippets
- **Visualization**: D3.js and custom visualization components
- **Testing**: Jest for unit and integration tests

## Installation

### Prerequisites
- Node.js (v16 or higher)
- npm or yarn
- MongoDB instance (local or cloud)

### Setup Steps

1. **Clone the repository**
   ```bash
   git clone https://github.com/rugved18-dev/AI-CODE-REVIEWER.git
   cd AI-Code-Debuger
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Configure environment variables**
   Create a `.env.local` file with:
   ```
   MONGODB_URI=your_mongodb_connection_string
   GEMINI_API_KEY=your_gemini_api_key
   ```

4. **Run the development server**
   ```bash
   npm run dev
   ```

5. **Open in browser**
   Navigate to `http://localhost:3000`

## Usage

### Debug Your Code
1. Navigate to the Debug page
2. Paste your code in the editor
3. Click "Start Debugging" to execute step-by-step
4. View variable states and execution flow in real-time

### Analyze Algorithm Complexity
1. Go to the Complexity Analyzer
2. Input your algorithm
3. Get instant time and space complexity analysis
4. Receive optimization suggestions

### Visualize Code Structure
1. Use the Code Structure Visualizer
2. See dependency graphs and structure hierarchies
3. Understand code relationships visually

### Take Challenges
1. Navigate to Challenges section
2. Select a challenge difficulty level
3. Debug the provided code to pass test cases
4. Track your progress and earn badges

## Project Structure

```
src/
├── app/                      # Next.js app directory
│   ├── layout.js            # Root layout
│   └── debug/               # Debug pages
├── components/              # Reusable React components
│   ├── CodeEditor.js        # Code input editor
│   ├── StepDebugger.js      # Step-through debugger
│   ├── AlgorithmVisualizer.js
│   ├── ComplexityAnalyzer.js
│   └── ...
├── pages/                   # API routes and pages
│   ├── api/                 # Backend API endpoints
│   │   ├── debug-steps.js
│   │   ├── analyze.js
│   │   ├── visualize-code.js
│   │   └── ...
│   └── ...
├── models/                  # Database models
│   ├── Challenge.js
│   ├── Snippet.js
│   └── UserGameStats.js
└── lib/                     # Utility functions
    ├── db.js               # Database connection
    └── json-parser.js
```

## API Endpoints

### Debugging
- `POST /api/debug-steps` - Get debugging steps for code
- `POST /api/instrument-code` - Instrument code for debugging

### Analysis
- `POST /api/analyze` - Analyze code
- `POST /api/complexity-analyzer` - Analyze time/space complexity
- `POST /api/structure-visualizer` - Visualize code structure

### Visualization
- `POST /api/visualize-code` - Generate code visualization
- `POST /api/algorithm-visualizer` - Create algorithm visualization

### Challenges
- `GET /api/challenge` - Get challenges
- `POST /api/challenge/submit` - Submit challenge solution
- `GET /api/challenge/stats` - Get user statistics

## Testing

Run the test suite:

```bash
# Run all tests
npm test

# Run tests in watch mode
npm run test:watch

# Run tests with coverage
npm run test:coverage
```

Test files include:
- Challenge generation and validation
- UI component tests
- API endpoint tests
- Language support testing

## Development

### Build for Production
```bash
npm run build
npm start
```

### Code Quality
- Follow the contributing guidelines in [CONTRIBUTING.md](CONTRIBUTING.md)
- Ensure all tests pass before submitting PRs
- Code should follow ESLint and Prettier configurations

## Contributing

We welcome contributions! Please see [CONTRIBUTING.md](CONTRIBUTING.md) for details on:
- Code style guidelines
- How to submit pull requests
- Bug reporting procedures
- Feature request process

## License

This project is licensed under the MIT License - see [LICENSE](LICENSE) for details.

## Code of Conduct

Please note that this project is released with a [Code of Conduct](CODE_OF_CONDUCT.md). By participating in this project you agree to abide by its terms.

## Security

For security concerns, please refer to [SECURITY.md](SECURITY.md) for responsible disclosure guidelines.

## Support

Need help? Check out:
- [Documentation](SUPPORT.md)
- [Troubleshooting Guide](debug/README_SETUP.md)
- [Setup Guide](debug/SETUP_CHECKLIST.md)

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for version history and updates.

## Contact

For questions or feedback, please open an issue on the GitHub repository.

---

**Happy Debugging! 🐛✨**
