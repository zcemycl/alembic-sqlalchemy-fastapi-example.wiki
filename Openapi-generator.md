1. Spin up your backend locally, like `http://localhost:8888/`
2. Download `openapi.json` from `http://localhost:8888/openapi.json`.
3. Download the openapi generator. `npm install @openapitools/openapi-generator-cli`.
4. Choose your openapi generator version via, `openapi-generator-cli version-manager list`. 
5. Generate the schema via `openapi-generator-cli generate  -g typescript-axios --generate-alias-as-model --additional-properties=useSingleRequestParameter=true -i openapi.json -o src/disinfoServiceApi --skip-validate-spec`.