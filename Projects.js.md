The projects.js page is the homepage of all projects or collections created by the Empathy Bytes team. It uses an array of data from a GraphQL query of Drupal that is mapped to a [Material UI grid](https://mui.com/material-ui/react-grid/) of collection card components, which displays these collections. 

The GraphQL query is structured as below. All content of the "Collection" type are queried, and this data is used in the collection card component.

```
export const query = graphql`
    query collectionQuery {
        collections: allNodeCollection {
            nodes {
                id
                path {
                    alias
                }
                title
                body {
                    summary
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
    `
```