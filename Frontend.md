<h2>Wireframe</h2>
<img src="./images/wireframe.png" alt="wireframe">
<br />


# Indexing
Upon successful rendering of the website, the application immediately makes use of the 
browser's web api's to run the remainder of the website's components. Essentially this operation
is deferred until the stack is cleared. This allows me to make predictive fetches using spatial 
locality while being conscientious of the event loop.

## Indexing includes:
* Making the Search bar's index
* Tab contents pre-rendered
* Current page products pre-render for product page

The following image highlights indexing and fetches made after all components have been rendered:

<img src="./images/indexing.png" alt="indexing">

## Search Bar
The search bar uses a trie tree to make an index of searched items. Searching for items
is case-insensitive. 

### isMember
Checks if an exact input is in the trie tree.

```javascript
isMember(word); // => True or False
```

### isLike
Checks if there is some resemblance of the query in the trie tree. It allows for
case-insensitive searches.

```javascript
isLike(word); // => True or False
```

### getLike
Returns the product object if the isLike query passes. 
```javascript
getLike(word); // => Object
```

<img src="./images/searchbar.gif" alt="searchbar.gif"/><br />


# Components

## Login
I utilized a modal approach using Redux to create a popup of the login or registration
on any location of the page. Using any of the createLogin or createRegister will initiate
the Login or Register component.

```javascript
createLogin: () => dispatch(createLogin())
createRegsiter: () => dispatch(createRegister())
```

<img src="./images/login.gif" alt="login.gif"/><br />

## Pages: Home, Favorites, Cart, Product
All pages makes use of a theme component. Theme components are styles of
components (a.k.a templates) which I've created which may be re-used.

### SelectionsCircular
This produces the smallest thumbnail available to create a listing, which
includes the image and title of the product.
In this example, it creates a 5xn checkered board product listing.

```jsx
<SelectionsCircular productIds={[1,2,3,4,5]} numCols={5}/>
```

<img src="./images/selection_circular.png" alt="login.gif"/><br />

### SelectionsFull
This produces the largest thumbnail available to create a listing, which
includes the price, rating, and title of the product.
In this example, it creates a 5xn checkered board product listing.

```jsx
<SelectionsFull productIds={[1,2,3,4,5]} numCols={5}/>
```

<img src="./images/selection_full.png" alt="login.gif"/><br />

### SelectionsLarge
This produces a large bordered thumbnail to create a listing only including the image and price.
In this example, it creates a 5xn checkered board product listing.

```jsx
<SelectionsLarge productIds={[1,2,3,4,5,6]} numCols={5}/>
```

<img src="./images/selection_large.png" alt="login.gif"/><br />

### SelectionsMedium
This produces a medium thumbnail to create a listing only including the image and price.
The first product will be the main showcased. In this example, it creates a 5xn checkered 
board product listing.

```jsx
<SelectionsMedium productIds={[1,2,3,4,5,6,7,8,9]} numCols={5}/>
```

<img src="./images/selection_medium.png" alt="login.gif"/><br />

### SelectionsSmall
This produces a small thumbnail to create a listing only including the image. 
In this example, it creates a 6xn checkered board product listing.

```jsx
<SelectionsSmall productIds={[1,2,3,4,5,6]} numCols={6}/>
```

<img src="./images/selection_small.png" alt="login.gif"/><br />


### SelectionsThumbnails
This produces a medium square-like thumbnail to create a listing only including the image and price.
In this example, it creates a 5xn checkered board product listing.

```jsx
<SelectionsThumbnails productIds={[1,2,3,4,5,6,7,8,9,10]} numCols={5}/>
```

<img src="./images/selection_thumbnail.png" alt="thumbnails"/><br />

