For the additional configuration, you should set the values via TypoScript Setup.

	plugin.tx_blogmaster.settings {

		blogRootPageId = 1
		singlePageId = 7
		categoryPageId = 9
		tagPageId = 10
		archivePageId = 23
		searchResultPageId = 5
		authorPageId = 24
		dateFormat = F j, Y, g:i a
		

		comments.active = 1

		# You can load new templates from other extensions
		customTheme {
			ExtensionName = blogmaster
			ThemeName = Default
		}

		pagination {
			insertBelow = 1
			insertAbove = 0
			itemsPerPage = 10
		}
		
		meta {
		   description = Welcome to the blog
		   keywords = keyword-1,keyword-2
		}
	}


### `blogRootPageId` : Blog Root Page Uid
This is a page which hold the blog home page. If you want to run the blog as your main root, just give the root page ID, or blog as a sub page item, give the ID of that page
It show all the recent posts there.

### `singlePageId` : Single Page Uid 
To show the detail view of a post, you should create a new page in the pagetree and add the Frontend plugin `Blogmaster` then choose What to Display as `Detail View`.


### `categoryPageId` : Category list view page Uid
Listing of all the posts from a specific category.


### `tagPageId` : Tag list view page Uid
Listing of all the posts from a specific tag.

### `archivePageId` : Archive page of the blog.
It shows the page posts based on the url params, eg: `site.com/archive/2016/` will show all the posts from year 2016, or `site.com/archive/2016/11/` will show posts from November 2016, or `site.com/archive/2016/11/23` posts from 23rd November 2016.

### `searchResultPageId` : Search Results Page Uid
Page which show the Search Results. 


### `authorPageId` : Author detail page uid
Shows the post from a particular author,  the url format looks like `site.com/author/username`

### `dateFormat` : Date format
The date format which showing in the Frontend views, eg: `F j, Y, g:i a` will result `March 10, 2001, 5:16 pm` for [more formats you should check here](http://php.net/manual/en/function.date.php)


### `comments.active` : Comment status 
Enable or disable comment feature globally. The comment form will appear only if this value is `true` even when the comment status of individual post are true.

### `customTheme` : Custom them settings
The extension itself contain a basic template, if any one build a theme for the views, you can do the following settings to load those themes instead of our default theme from the `EXT:blogmaster`
Eg: A TYPO3 `EXT:blogmaster_themes` which provides theme. You can load those themes by settings the typoscript configuration as follows.

	customTheme {
		ExtensionName = blogmaster_themes # this will be the extension key of the 3party theme
		ThemeName = Default # This will be the theme name. so in one theme extension you can include multiple themes, by changing this value will switch the theme folder
	}

### `pagination` : Pagination settings

* `pagination.insertBelow` : Insert the pagination below the content area
* `pagination.insertAbove` : Insert the pagination above the content area
* `pagination.itemsPerPage` : Items per page

### `meta` : Page meta tag
* `meta.description` : Default description meta tag for home page
* `meta.keywords` : Default keywords meta tag for home page