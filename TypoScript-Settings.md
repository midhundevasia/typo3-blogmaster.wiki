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

    
		blogTitle = 
		blogTagline = 
		titleSeparator = |
		enableFeeds = 1

		# set the locale for the language changes in the core functions, like datetime
		locale = en_US
		timezone = Europe/Berlin

		# Backend settings
		backend {
			# Show the date format in the backend list views
			dateFormat = F j, Y, g:i a
		}

		enableOpenGraph = 1
		facebook {
			appId =
			admins =
		}

		defaultCommentStatus = pending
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

### `blogTitle` : Blog Title
This blog title will be appear in all the views. And also used in the Feeds.

### `blogTagline` : Tagline
A Tagline for the blog, and it will append to the title for some views and also used in the Feeds.

### `titleSeparator` : A seperator
Seperator for title tags, Eg: `My Blog | Powered by Blogmaster`

### `enableFeeds` : Feed feature status
Enable or disable Feed feature. When you set this value, you can see the feed links in the header tag.
There are two types of FEEDs are available, Blog Feed and CommentsFeed.

### `locale` : Locale
Option for set new locale for your site, Default is `en_US`, when site language other than `en` you should specify that. 

### `backend` : Only for backend
* `dateFormat` : Show the date format in the backend list views 
eg: `F j, Y, g:i a` will result `March 10, 2001, 5:16 pm` for [more formats you should check here](http://php.net/manual/en/function.date.php)


### `enableOpenGraph` : Enable opengraph protocol

### `facebook`.`appId`, `facebook`.`admins` : For Opengraph

### `defaultCommentStatus` : Default comment status
possible values are `pending`, `publish`, `spam`

### `timezone` : timezone for PHP and JavaScript
You should add this value that match with your server timezone value 
Eg: `timezone = Europe/Berlin`