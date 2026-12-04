name: Render Remotion Video
on:
  workflow_dispatch:
    inputs:
      composition_id:
        description: 'Composition ID (khali rakhle auto-detect korbe)'
        required: false
        default: ''

jobs:
  render:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20

      - name: Unzip & Render
        run: |
          ZIP_FILE=$(ls *.zip | head -n 1)
          unzip -o "$ZIP_FILE" -d project
          PROJ_DIR=$(dirname "$(find project -maxdepth 3 -name 'package.json' | head -n 1)")
          cd "$PROJ_DIR"
          npm install
          COMP_ID="${{ inputs.composition_id }}"
          if [ -z "$COMP_ID" ]; then
            ROOT_FILE=$(find . -maxdepth 3 -iname 'Root.*' | head -n 1)
            COMP_ID=$(grep -hoE 'id=["'\''][^"'\'']+["'\'']' "$ROOT_FILE" | head -n 1 | sed -E 's/id=["'\'']([^"'\'']+)["'\'']/\1/')
          fi
          echo "Rendering Composition: $COMP_ID"
          npx remotion render "$COMP_ID" "$GITHUB_WORKSPACE/out.mp4"

      - uses: actions/upload-artifact@v4
        with:
          name: rendered-video
          path: out.mp4
# Ojeint
