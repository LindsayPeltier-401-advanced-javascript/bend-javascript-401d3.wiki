Using Mongoose, you can imbed documents within other documents. This allows you to nest schema and to create paths to allow for data validation over a group of fields. Subdocuments are represented either as an array of documents or as singly nested documents. 

**There are two ways to create a document with sub-documents:**
1. You can pass a nested object into the newModel.
2. You can add properties into the created document.

**To update a subdocument:**
1. Use findOne to find the document
2. Get the array
3. Change the array
4. Run 