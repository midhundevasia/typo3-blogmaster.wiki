Add the bellow settings in the `'fixedPostVars' => array ()`


## Set single post URL configuration.


    'post' => array (
        array(
            'GETvar' => 'tx_blogmaster_blog[post]',
            'lookUpTable' => [
                'table' => 'tx_blogmaster_domain_model_post',
                'id_field' => 'uid',
                'alias_field' => 'IF(slug!="",slug,title)',
                'useUniqueCache' => 1,
                'useUniqueCache_conf' => [
                    'strtolower' => 1,
                    'spaceCharacter' => '-',
                ],
                'noMatch' => 'bypass',
            ],
        ),
    ),


## Set URL configuration for category.

    'category' => array (
		array (
			'GETvar' => 'tx_blogmaster_blog[category]',
			'lookUpTable' => [
				'table' => 'tx_blogmaster_domain_model_category',
				'id_field' => 'uid',
				'alias_field' => 'IF(slug!="",slug,title)',
				'useUniqueCache' => 1,
				'useUniqueCache_conf' => [
					'strtolower' => 1,
					'spaceCharacter' => '-',
				],
				'noMatch' => 'bypass',
			],
		),
	)

## Set URL configuration for tag.

	'tag' => array (
		array (
			'GETvar' => 'tx_blogmaster_blog[tag]',
			'lookUpTable' => [
				'table' => 'tx_blogmaster_domain_model_tag',
				'id_field' => 'uid',
				'alias_field' => 'IF(slug!="",slug,title)',
				'useUniqueCache' => 1,
				'useUniqueCache_conf' => [
					'strtolower' => 1,
					'spaceCharacter' => '-',
				],
				'noMatch' => 'bypass',
			],
		),
	),

## Set URL configuration for archive.

	'archive' => array(
		array(
			'GETvar' => 'tx_blogmaster_blog[year]',
		),
		array(
			'GETvar' => 'tx_blogmaster_blog[month]' ,
		),
		array(
			'GETvar' => 'tx_blogmaster_blog[day]' ,
		),
	),

## Set URL configuration for author.

	'author' => array(
		array(
			'GETvar' => 'tx_blogmaster_blog[author]',
		)
	),


## Pagination URL

	'postVarSets' => array(
		'_DEFAULT' => array(
			'page' => array(
				array(
					'GETvar' => 'tx_blogmaster_blog[@widget_0][currentPage]',
				),
			)
		),
	)

## Feed URL
Setup a feed url you should enable that via Typoscript configuration. `plugin.tx_blogmaster.settings.enableFeed`. And add the following code under `postVarSets` of the realurl config

    'feed' => array (
		array (
			'GETvar' => 'tx_blogmaster_blog[service][feed]',
		),
	),
	'comments' => array(
		array(
			'GETvar' => 'tx_blogmaster_blog[service][commentsFeed]',
		)
	),	


Example URLs are

    site.com/feed
    site.com/comments/feed