
# REST API Documentation
### Server answer schema
All described in this documentation requests are giving common answer. It is builded by next template.

    {
    	"code": Integer,			// HTTP status code
    	"message": String,			// Description about server answer
    	"data": Object || Array			// Optional. Contains requested data
    }

### ShortID references
This REST server using MongoDB for keeping data. It's deocument "_id" field is not suitable for use in URL paths. So I decided to use CRC32 for creating short and easy ID. Unique characteristic of document + timestamp and converted to hex.

> **DocName** = 'Unique title';
> **TimeStamp** = Date.now();
> ShortID = crc32( **DocName** + **TimeStamp**)

    {
    	"code": Integer,			// HTTP status code
    	"message": String,			// Description about server answer
    	"data": Object || Array			// Optional. Contains requested data
    }

## Category create
Creates new category.
#### `[POST]` /api/category/add

##### Body data (URL-Encoded)

    urlName: String			// Category name in URL
    name: String			// Category text name

## Categories list
Retrieves all blog categories.
#### `[GET]` /api/categories/list

## Article create
Creates new article.
#### `[POST]` /api/article/create

##### Body data (URL-Encoded)

    title: String			// Article title
    image: String			// Article image name in "/uploads" folder
    text: String			// Article text
    author: String			// Article author
    category: String		// ShortID of category in which article will be created

## Article edit
Edit article request.
#### `[PUT]` /api/article/ *#articleShortID*

##### Path parameters

    #articleShortID : String			// Article ShortID

##### Body data (URL-Encoded)

    title: String			// Article title
    image: String			// Article image name in "/uploads" folder
    text: String			// Article text
    author: String			// Article author
    category: String		// ShortID of category in which article will be created
    
## Article delete
Article delete request.
#### `[DELETE]` /api/article/ *#articleShortID* /delete

## Article publish
Request for activating article. Sets to visible state.
#### `[PUT]` /api/article/ *#articleShortID* /publish

## Article unpublish
Request for deactivating article. Sets to invisible state.
#### `[PUT]` /api/article/ *#articleShortID* /unpublish

## Article information
Article information request. Returns all data about.
#### `[PUT]` /api/article/ *#articleShortID*

## Articles list
Request for articles array. May return all articles or only for selected category
#### `[GET]` /api/articles/ *#categoryURLname* /list

##### Path parameters

    #categoryURLname: String			// Optional. Category url name

## Article comment create
Sends comment for article.
#### `[POST]` /api/comment/add

##### Body data (URL-Encoded)

    text: String			// Comment text
    article: String			// ShortID for article in which comment will be set
    author: String			// Comment author