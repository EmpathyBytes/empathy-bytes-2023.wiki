The collection.js file under the templates folder creates a page for each collection of interviews. 

The GraphQL query is structured as below. This query pulls all relevant fields of a collection by its ID, then finds all article content types with the corresponding collection id in order to populate the page with the collection's interviews.

```
export const query = graphql`
    query Collections ($CollectionId: String!) {
        collection: nodeCollection(id: { eq: $CollectionId }) {
            id
            title
            body {
                processed
            }
            relationships {
                field_image {
                    uri {
                        url
                        value
                    }
                }
            }
        }
        interview: allNodeArticle(filter: {field_collection: {eq: $CollectionId}}) {
            nodes {
                path {
                    alias
                }
                id
                title
                field_author
                field_hg_dateline
                field_blurb
                body {
                    processed
                }
                relationships {
                    field_image {
                        uri {
                            url
                        }
                    }
                }
            }
        }
    }
`;
```