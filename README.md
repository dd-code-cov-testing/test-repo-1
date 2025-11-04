# Test Repo for Datadog Code Coverage Onboarding

This is a minimal Node.js repository for testing Datadog Code Coverage onboarding and user testing.

## Project Structure

```
test-repo-1/
├── .github/
│   └── workflows/
│       └── coverage.yml       # GitHub Actions workflow
├── src/
│   ├── sum.js                 # Simple add function
│   └── sum.test.js           # Jest tests
├── .gitignore
├── .nvmrc                     # Node 20
├── package.json
└── README.md
```

## Setup

### Prerequisites

- Node.js 20 (specified in `.nvmrc`)
- npm

### Installation

```bash
npm install
```

### Running Tests

```bash
npm test
```

This will run Jest with coverage enabled and generate an LCOV report in `coverage/lcov.info`.

## GitHub Actions Workflow

The `.github/workflows/coverage.yml` workflow:

1. Triggers on `pull_request` and `push` events
2. Checks out the code
3. Sets up Node.js using the version in `.nvmrc`
4. Installs dependencies with `npm ci`
5. Runs tests and generates coverage with `npm test`
6. Installs `@datadog/datadog-ci` globally
7. Uploads coverage to Datadog with `datadog-ci coverage upload .`

### Required GitHub Secret

Add the following secret to your GitHub repository:

- `DD_API_KEY`: Your Datadog API key

**To add the secret:**
1. Go to your repository on GitHub
2. Navigate to Settings → Secrets and variables → Actions
3. Click "New repository secret"
4. Name: `DD_API_KEY`
5. Value: Your Datadog API key
6. Click "Add secret"

## Expected Result

**Without GitHub App Integration:**

- ✅ CI workflow runs successfully
- ✅ Tests pass (2 passing tests)
- ✅ LCOV coverage report is generated
- ✅ Coverage data is uploaded to Datadog
- ✅ You can view coverage data in the Datadog Code Coverage UI
- ❌ **PR comments will NOT appear** (requires GitHub App)
- ❌ **PR data will NOT appear in Datadog UI** (requires GitHub App)
- ❌ **Source code preview will NOT work** (requires GitHub App)

**Why?** The GitHub App provides the necessary permissions and webhooks for:
- Writing PR comments
- Reading PR metadata
- Accessing source code for detailed views

## Connecting the Datadog GitHub App

To enable full functionality (PR comments, PR data, source code preview), complete these steps:

### Checklist

- [ ] Navigate to [Datadog GitHub Integration](https://app.datadoghq.com/integrations/github)
- [ ] Click "Install GitHub App" or "Configure"
- [ ] Select the repositories you want to integrate (or all repositories)
- [ ] Ensure the following permissions are granted:
  - **Contents**: Read (for source code preview)
  - **Pull Requests**: Write (for PR comments)
  - **Checks**: Write (for PR Gates)
- [ ] Ensure the following webhooks are enabled:
  - Pull request
  - Pull request review
  - Pull request review comment
  - Push
- [ ] Complete the installation
- [ ] Verify the green check mark appears in the GitHub Integration page in Datadog

### After Connecting the GitHub App

Once the GitHub App is connected:

- ✅ Datadog will post PR comments with coverage percentages
- ✅ PR data will appear in the Datadog Code Coverage UI
- ✅ You can view source code with line-by-line coverage details
- ✅ PR Gates will work (if configured)

## Troubleshooting

### Coverage upload fails

If you see "Could not sync git metadata" error:
```bash
datadog-ci coverage upload --skip-git-metadata-upload=1 .
```

### Format not detected

If coverage format is not detected automatically:
```bash
datadog-ci coverage upload --format=lcov coverage/lcov.info
```

## Resources

- [Datadog Code Coverage Setup Documentation](https://docs.datadoghq.com/code_coverage/setup/?tab=github)
- [datadog-ci CLI Documentation](https://github.com/DataDog/datadog-ci)
- [Jest Coverage Documentation](https://jestjs.io/docs/cli#--coverageboolean)

