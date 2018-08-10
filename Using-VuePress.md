## Preview Locally
1. Run `npm run docs:dev`
2. Navigate to port on 'Done' message.
    - For example `http://localhost:8080/docs-site/`

## Deploy
1. Run deploy script with `bash deploy.sh`
    - Make sure that [yarn](https://yarnpkg.com/en/docs/install) is installed before running
    - If using Windows, make sure to use a command line with bash like 'Git Bash'


## Troubleshooting 
### Errors when building locally? 
1. Stop (`CMD + Z`) and rerun start script `npm run docs:dev`
2. If still errors, look for '<' in problem file not wrapped in code syntax.
    - Issues with files can be found at the top of red error text.
3. Look for images that are being called but do not exist in the file system. 
