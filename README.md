# Monorepo Template

A template to create a monorepo SST ❍ Ion project.

## Get started

1. Use this template to [create your own repo](https://github.com/jeffcordova/sst-template).

2. Input repo name.

3. Create repo.

4. ```bash
   gh repo clone jeffcordova/[REPO-NAME]
   ```

5. Find and replace “sst-template” to [REPO-NAME]

6. Open infra > storage.ts

7. Rename s3 bucket if needed.

8. Rename DynamoDB table. ex TableName -> Dynamo will rename to TableName-STAGE-TableNameTable

9. Set primary fields in dynamo db table.

10. Set primary index hashKey and rangeKey.

11. Open infra > api.ts

12. Set routes and rename *.main files.

13. Go to packages/functions/src and rename create.ts to new file name set in previous step.

14. Rename the tablename in Resource.[TABLE-NAME].name

15. Place actual data structure in the Item in the params variable.

16. Install dependencies

    ```bash
    npm install
    ```

17. Run in dev
    ```bash
    npx sst dev
    ```

18. Deploy!

    ```bash
    npx sst deploy --stage prod
    ```

19. Optionally, enable [_git push to deploy_](https://ion.sst.dev/docs/console/#autodeploy).

20. Delete app once done.
    ```bash
    npx sst remove --stage prod
    ```

