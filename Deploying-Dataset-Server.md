# Deploying the PAD Dataset Registry with GitHub Pages

Here are detailed instructions for configuring GitHub Pages and deploying the PAD dataset registry code:

## 1. Initial Repository Setup

1. **Create or use an existing GitHub repository**
   - If starting new: Create a repository named `pad_dataset_registry` in your GitHub account
   - If using existing: Make sure you have admin or write access to the repository

2. **Clone the repository locally**
   ```bash
   git clone https://github.com/YourOrganization/pad_dataset_registry.git
   cd pad_dataset_registry
   ```

3. **Create a new branch for the dataset server (if not already done)**
   ```bash
   git checkout -b dataset_server
   ```

## 2. Add the Code Structure

1. **Copy or implement the structure we created**
   - Make sure all directories and files are in their correct locations
   - Ensure proper file permissions (make scripts executable)
   ```bash
   chmod +x docs/_scripts/*.py
   ```

2. **Set up Python dependencies**
   - Create a requirements file for the scripts
   ```bash
   echo "pandas
   jsonschema
   requests" > docs/_scripts/requirements.txt
   ```

## 3. Configure GitHub Pages

1. **Enable GitHub Pages in the repository settings**
   - Go to the repository on GitHub
   - Click on "Settings" > "Pages"
   - Under "Source", select the branch (`main` or `gh-pages`)
   - Set directory to `/docs`
   - Click "Save"

2. **Set up custom domain (optional)**
   - If you have a custom domain, you can configure it in the same Pages settings
   - Add a CNAME file in the docs directory:
   ```bash
   echo "your-custom-domain.com" > docs/CNAME
   ```

3. **Configure _config.yml properly**
   - Edit `docs/_config.yml` to match your organization:
   ```yaml
   title: PAD Dataset Registry
   description: A repository of Paper Analytical Device (PAD) datasets for machine learning models
   baseurl: "/pad_dataset_registry"  # Update this if repository name is different
   url: "https://YourOrganization.github.io"  # Update with your GitHub username/org
   ```

## 4. Configure GitHub Actions

1. **Set up GitHub Actions permissions**
   - Go to "Settings" > "Actions" > "General"
   - Under "Workflow permissions", select "Read and write permissions"
   - Click "Save"

2. **Create repository secrets if needed**
   - If your workflow needs access tokens, go to "Settings" > "Secrets and variables" > "Actions"
   - Click "New repository secret" and add any required secrets

3. **Ensure the workflow file has proper permissions**
   ```bash
   chmod 644 .github/workflows/build-and-deploy.yml
   ```

## 5. Prepare Initial Dataset

1. **Generate a Croissant JSONLD file for an existing dataset**
   ```bash
   cd docs/_scripts
   python create_croissant.py --dataset-dir ../../datasets/FHI2020_Stratified_Sampling
   ```

2. **Validate the Croissant JSONLD file**
   ```bash
   python validate_croissant.py
   ```

3. **Generate the dataset catalog**
   ```bash
   python generate_catalog.py
   ```

## 6. Local Testing (Optional)

1. **Install Jekyll locally**
   ```bash
   cd docs
   gem install bundler jekyll
   bundle install
   ```

2. **Run the Jekyll site locally**
   ```bash
   bundle exec jekyll serve
   ```

3. **View the site in your browser**
   - Open http://localhost:4000/pad_dataset_registry/

## 7. Commit and Push Changes

1. **Add the files to git**
   ```bash
   git add .
   git commit -m "Implement Croissant-compliant dataset server"
   ```

2. **Push to GitHub**
   ```bash
   git push origin dataset_server
   ```

## 8. Create Pull Request and Merge

1. **Create a Pull Request on GitHub**
   - Go to the repository on GitHub
   - Click on "Pull requests" > "New pull request"
   - Select `dataset_server` as the compare branch
   - Click "Create pull request"
   - Add a detailed description of the changes
   - Click "Create pull request"

2. **Review the build output**
   - After creating the PR, GitHub Actions will run
   - Check the Actions tab to ensure the workflow succeeds

3. **Merge the Pull Request**
   - Once all checks pass, click "Merge pull request"
   - Click "Confirm merge"

## 9. Deploy to GitHub Pages

1. **Trigger the deployment workflow**
   - After merging, go to the Actions tab
   - Find the "Build and Deploy GitHub Pages" workflow
   - Click on it to see the progress
   - If it doesn't run automatically, you can manually trigger it

2. **Check deployment status**
   - Once the workflow completes, check the "Pages" build status
   - Wait for the deployment to complete

3. **View the deployed site**
   - Go to Settings > Pages to find the published URL
   - Access your site at: https://YourOrganization.github.io/pad_dataset_registry/

## 10. Adding New Datasets

1. **Create a new dataset directory**
   ```bash
   mkdir -p datasets/NewDatasetName
   ```

2. **Add dataset files**
   - Add `metadata_dev.csv`, `metadata_test.csv`, etc.

3. **Generate a Croissant JSONLD file**
   ```bash
   cd docs/_scripts
   python create_croissant.py --dataset-dir ../../datasets/NewDatasetName
   ```

4. **Commit and push the new dataset**
   ```bash
   git add datasets/NewDatasetName
   git commit -m "Add NewDatasetName dataset"
   git push origin main
   ```

5. **Automated deployment will update the site**
   - GitHub Actions will automatically:
     - Validate the Croissant JSONLD file
     - Generate the dataset catalog
     - Build and deploy the site

## 11. Troubleshooting

1. **If GitHub Pages doesn't build**
   - Check the Actions tab for error messages
   - Make sure the correct branch is selected in Pages settings
   - Verify the workflow file has the correct syntax

2. **If Jekyll build fails**
   - Look for syntax errors in your Liquid templates or YAML frontmatter
   - Check for missing dependencies in the Gemfile
   - Verify that the `_config.yml` is properly formatted

3. **If API endpoints don't work**
   - Check that the .nojekyll file exists in the docs directory
   - Verify that the JSON files are properly formatted
   - Make sure the file paths in the URLs are correct

4. **If scripts fail**
   - Install dependencies: `pip install -r docs/_scripts/requirements.txt`
   - Check file permissions: `chmod +x docs/_scripts/*.py`
   - Look for Python version compatibility issues

By following these steps, you'll have a fully functional Croissant-compliant dataset server running on GitHub Pages. The server will automatically update whenever new datasets are added or existing ones are modified.