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