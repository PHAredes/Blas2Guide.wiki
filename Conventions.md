## Names

#### snake_case

- Use **snake_case** for files and folder names (camelCase/PascalCase are allowed if it makes an abbreviation clearer, as in WoS (Weight of Sin))

#### index.md

- If a file inside a folder would have the same name as the folder, use "index.md" instead
- To link a index.md file, use "file_path/" (omitting the index.md file name).
  - Example: To link "technique/index.md", use "technique/"

#### file_name.md

- For adding links with markdown extension, use "path_to_file/file_name" and omit the extension.
  - Example To link "docs/templates/scene_template.md", use "docs/templates/scene_template"

## Pull Request

### Small and focused on one thing

- Please keep the PR's small and focused on one thing
- Please follow the format of creating branches
  - feature/[feature name]: This branch should contain changes for a specific feature
    - Example: feature/dark-mode
  - bugfix/[bug name]: This branch should contain only bug fixes for a specific bug
    - Example bugfix/bug-1