	<?php
	$GLOBALS['TYPO3_CONF_VARS']['EXTCONF']['realurl'] = array(
		'_DEFAULT' => 
		array (
			'init' => 
				array (
					'enableCHashCache' => true,
					'appendMissingSlash' => 'ifNotFile,redirect',
					'adminJumpToBackend' => true,
					'enableUrlDecodeCache' => true,
					'enableUrlEncodeCache' => true,
					'emptyUrlReturnValue' => '/',
				),
			'pagePath' => 
				array (
					'type' => 'user',
					'userFunc' => 'EXT:realurl/class.tx_realurl_advanced.php:&tx_realurl_advanced->main',
					'spaceCharacter' => '-',
					'languageGetVar' => 'L',
					'rootpage_id' => '1',
				),
				'fixedPostVars' => array (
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
						'feed' => array(
							array(
								'GETvar' => 'tx_blogmaster_blog[service][feed]',
							),
						)
					),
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
					),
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

					'author' => array(
						array(
							'GETvar' => 'tx_blogmaster_blog[author]',
						)
					),

					'7' => 'post',
					'9' => 'category',
					'10' => 'tag',
					'23' => 'archive',
					'24' => 'author',
				),
				'postVarSets' => array (
					'_DEFAULT' => array (
						'page' => array (
							array(
								'GETvar' => 'tx_blogmaster_blog[@widget_0][currentPage]',
							),
						),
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
					),
				),
			'fileName' => 
				array (
					'defaultToHTMLsuffixOnPrev' => 0,
					'acceptHTMLsuffix' => 1,
					'index' => 
						array (
							'print' => 
								array (
									'keyValues' => 
										array (
											'type' => 98,
										),
								),
							'sitemap' => 
								array (
									'keyValues' => 
										array (
											'type' => 3000,
										),
								),
						),
				),
		),
	);