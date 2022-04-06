```mermaid
graph TD;
  codegen-- reads -->schema;
  codegen-- generates -->model;
  codegen-- generates -->query;
  react-- enhances -->model;
  query-- returns -->model;
  integrations-- add to -->schema;
  schema-- describes -->model;
```
![Screen Shot 2022-04-06 at 10 00 20 AM](https://user-images.githubusercontent.com/1009003/161992263-2877f79a-6ffd-476c-b033-346e125634b7.png)

