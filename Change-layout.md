# Changing the layout and design

Changing the layout requires basic HTML skills. This chapter describes how you can change the design and is targeted to somewhat advanced users.

## Skins

The system supports configuring "Skins". A skin is basically a PHP class which configures the paths to Template-, CSS-, JavaScript- and image files. You can configure multiple skins, but only one skin will be active at one time.
The active skin can be changed in the AdminCenter at Settings -> Frontend -> "Skin". The standard delivery contains:

* DefaultBootstrapSkin: The simple default skin.
* GreenBootstrapSkin: A simple green skin.
* SchedioartFootballSkin: Advanced green-white design containing football elements.

## The template engine

Layout files have the suffix .twig and are located at the sub-folder _templates_. They follow the syntax used by the underlying template engine Twig.
All possible command and functions are explained on the web pages of [Twig](http://twig.sensiolabs.org/doc/templates.html).

## Special placeholders

Every template can use the following placeholders and functions:

* i18n.getMessage("mykey"): Provides the output message with specified key. If no message could be found, "???mykey???" will be returned.
* env.getUser(): Provides information about the current user. The ID can be obtained by calling env.getUser().id.
* env.getRequestParameter("parameter_name"): Provides the value of the passed request parameter. If no value is available, the return value is null.
* env.getConfig("context_root"): Provides the path to the software folder, for instance in order to refer to images on the server. The function env.getConfig() will provide the value of any desired configuration parameter.

Example:

`{% extends "base.twig" %}`

`{% block page_title %}`
`{{ i18n.getMessage("hallo_navlabel") }}`
`{% endblock %}`

`{% block page_content %}`

`<p>{{ i18n.getMessage("hello_content") }}, {{ env.getUser().username }}</p>`

`{% endblock %}`

## The Default Layout: Twitter Bootstrap

The standard skins are based on the CSS framework Bootstrap 2.3.2, which contains the CSS and JavaScript code of all basic elements. It ensures cross-browser support and responsive design so that the website is also usable by mobile devices.
Additionally, you can use the JavaScript library jQuery at every page.

## Edit an existing template file

1. Save your changes.
1. Upload the file to your server and override the existing files.
1. Log in to the AdminCenter and click on "Empty Cache".

## Create a new skin

If you want to change the design, it is recommended to a create a new skin in order to not loose changes when installing new updates:

1. Create a new file: /classes/skins/MyNewCoolSkin.class.php
1. Copy the contents from /classes/skins/DefaultBootstrapSkin.class.php.
1. Alter the class as per your needs.
1. Upload the new skin class.
1. Log on to the AdminCenter.
1. Go to "Settings" => "Frontend" and enter the new skin name at "Skin" (here: "MyNewCoolSkin").
1. Click on "Empty Cache".

The skin class could be implemented as follows:

    class MyNewCoolSkin implements ISkin {
	private $_websoccer;
	
	public function __construct($websoccer) {
		$this->_websoccer = $websoccer;
	}
	
	public function getTemplatesSubDirectory() {
		return "coolnew";
	}
	
	public function getCssSources() {
		$dir = $this->_websoccer->getConfig("context_root") . "/css/";
		$files[] = $dir . "mynewskinstyling.css";
		$files[] = $dir . "websoccer.css";
		
		return $files;
	}
	
	public function getJavaScriptSources() {
		$dir = $this->_websoccer->getConfig("context_root") . "/js/";
		$files[] = 
			"http://ajax.googleapis.com/ajax/libs/jquery/1.9.0/jquery.min.js";
		$files[] = $dir . "jquery.blockUI.js";
		$files[] = $dir . "wsbase.js";

		return $files;
	}
	
	public function getTemplate($templateName) {
		return $templateName .".twig";
	}
	
	public function getImage($fileName) {
		if (file_exists(BASE_FOLDER . "/img/" . $fileName)) {
			return $this->_websoccer->getConfig("context_root") 
				. "/img/" . $fileName;
		}
		
		return FALSE;
	}
	
	public function __toString() {
		return "MyNewCoolSkin";
	}
    }

**Important:** The class name must end with "Skin"!