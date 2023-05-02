This template creates a page for each interview. Interviews are article content types in Drupal. 

The GraphQL query is structured as follows. The article ID in Drupal is used to identify the interview for which the page is being created.

```
export const query = graphql`
    query($ArticleId: String!) {
        nodeArticle(id: { eq: $ArticleId }) {
        field_author
        
        field_hg_dateline
        id
        title
        body {
            processed
        }
        field_transcript {
            processed
        }
        relationships {
            field_image {
                localFile {
                    url
                }
            }
            field_audio {
                path {
                    alias
                }
                internal {
                    contentFilePath
                }
            }
        }
    }
}
`;
```