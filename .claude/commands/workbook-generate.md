Generate a new Aseprite workbook using the configured parameters.

This command will:
1. Load configuration from config/master_config.yaml
2. Generate workbook pages with 1996 Klutz Press styling
3. Apply aesthetic rules (70/20/10 color distribution)
4. Add print simulation artifacts
5. Validate output against project standards
6. Save generated workbook to output directory

Usage: /workbook-generate [pages] [output-dir]