Please follow these steps to get started with this template:

#### 1. Clone it!
```sh
git clone git@github.com:maxam2017/react-lib-template.git --depth=1
```

#### 2. Replace {{ name }} with your component's name.
This should match your repository name as expected.

#### 3. Don't forget to update the `name` and `description` fields in `package.json`.
By default, this is a scoped package. If you want to remove the scope, just update the package name.

#### 4. Create a new repository
Don't forget to set up protected branches for safety (recommended)

#### 5. Set up secrets for workflows

a. `GH_TOKEN`

<img src="https://user-images.githubusercontent.com/25841814/212558028-df68b193-29df-4f92-b142-2a3f705e51eb.jpeg" width="500"/>

If you're using semantic-release with a private repository + release branch is protected branch, the token needs the following permissions:
- code: for creating a release commit
- commit status: update status of latest commit in release branch
- issue: create issue if release failed
- pull request: create comment on pull request if release is successful

b. `NPM_TOKEN`

<img src="https://user-images.githubusercontent.com/25841814/212558384-4f587d3a-13b0-43d0-945d-2902f068576a.png" width="500"/>

Please generate npm access token via https://www.npmjs.com/settings/{USERNAME}/tokens/new

--- END ---