# Wiki Markup Guide - Links & Files
This page provides a guide for adding an assortment of links to a wiki page.
## Wiki Guides
* [Formatting & Layout](Wiki-Formatting)
* [Macros](Wiki-Macros)
## Index
* [External Links](#External)
* [File Links](#File)
* [Image Links](#Image)
* [Hyperlinking Images](#Hyperlinking)
* [Wrapped Content](#Wrapped)
* [Project Links](#Project)
{anchor:External}
## External Links
_External links allow you to link to any url outside your project._

##### Source Markup
{{
[http://www.codeplex.com](http://www.codeplex.com)
[CodePlex](http://www.codeplex.com)
[Email Someone](mailto:someone@codeplex.com)
}}

##### Rendered Markup
[http://www.codeplex.com](http://www.codeplex.com)
[CodePlex](http://www.codeplex.com)
[Email Someone](mailto:someone@codeplex.com) 
{anchor:File}
## File Links
_File links allow you to link to files that you have uploaded on to a wiki page._

##### Source Markup
{{
[_file id_](Wiki Formatting__file id_)
[Friendly Text](Wiki Formatting__file id_)

// Note:
// Leading and trailing whitespace is considered part of the file name in the following markup
[_file name_](Wiki Formatting__file name_)
[Friendly Text](Wiki Formatting__file name_)
 
// Examples:
[1018](Wiki Formatting_1018)
[Green Hexagon](Wiki Formatting_1018)
[project_icon_lrg.gif](Wiki Formatting_project_icon_lrg.gif)
[Green Hexagon](Wiki Formatting_project_icon_lrg.gif)
}}

##### Rendered Markup
[1018](Wiki Formatting_1018)
[Green Hexagon](Wiki Formatting_1018)
[project_icon_lrg.gif](Wiki Formatting_project_icon_lrg.gif)
[Green Hexagon](Wiki Formatting_project_icon_lrg.gif)

{anchor:Image}
## Image Links
_Image links allow you to link to images, either uploaded to a wiki page or hosted elsewhere and linked from the wiki._

##### Source Markup
{{
![](Wiki Formatting__file id_)
![Alternate Text](Wiki Formatting__file id_)

// Note: 
// Leading and trailing whitespace is considered part of the file name in the following markup
![](Wiki Formatting__file name_)
![Alternate Text](Wiki Formatting__file name_)

![](Wiki Formatting_http://msdn.microsoft.com/en-us/vstudio/cc304057.codeplex-thumb.png)
![CodePlex Thumbnail](Wiki Formatting_http://msdn.microsoft.com/en-us/vstudio/cc304057.codeplex-thumb.png)

// Examples: 
![](Wiki Formatting_1018)
![Green Hexagon](Wiki Formatting_1018)
![](Wiki Formatting_project_icon_lrg.gif)
![Green Hexagon](Wiki Formatting_project_icon_lrg.gif)
![](Wiki Formatting_http://msdn.microsoft.com/en-us/vstudio/cc304057.codeplex-thumb.png)
![CodePlex Thumbnail](Wiki Formatting_http://msdn.microsoft.com/en-us/vstudio/cc304057.codeplex-thumb.png)
}}

##### Rendered Markup
![](Wiki Formatting_1018)
![Green Hexagon](Wiki Formatting_1018)
![](Wiki Formatting_project_icon_lrg.gif)
![Green Hexagon](Wiki Formatting_project_icon_lrg.gif)

![](Wiki Formatting_http://msdn.microsoft.com/en-us/vstudio/cc304057.codeplex-thumb.png)

![CodePlex Thumbnail](Wiki Formatting_http://msdn.microsoft.com/en-us/vstudio/cc304057.codeplex-thumb.png)
{anchor:Hyperlinking}
## Hyperlinking Images
_Images can be hyperlinked using the format below._

##### Source Markup
{{
![<Friendly Name>](Wiki Formatting_<image name or link to the image>|<URL pointed to by image>)

//For example:

![My Image](Wiki Formatting_http://www.domain.com/myimage.jpg|http://www.domain.com)

![My Image](Wiki Formatting_my_image.jpg|http://www.domain.com)
}}
##### Rendered Markup
![CodePlex](Wiki Formatting_http://blogs.msdn.com/blogfiles/codeplex/WindowsLiveWriter/HyperlinkimagesinyourwikipagesnewTinyMCE_F5D1/image_12.png|http://www.codeplex.com/)
{anchor:Wrapped}
## Wrapped Content
_Images also allow you to wrap content around the left or right side of it._

##### Source Markup
{{
<![](Wiki Formatting_http://www.domain.com/myimage.jpg) This content will flow around the image on the right hand side.
>[imagehttp://www.domain.com/myimage.jpg](imagehttp___www.domain.com_myimage.jpg) This content will flow around the image on the left hand side.
}}

##### Rendered Markup
<![](Wiki Formatting_1018) This content will flow around the image on the right hand side.
>![](Wiki Formatting_1018) This content will flow around the image on the left hand side.

{anchor:Project}
## Project Links
_Project links allow you to link to other pages in your project._

Note: Release, discussion, and work item IDs are found on their detail page under "Wiki Link". For releases this will be on the top right corner instead of listed under the release's details. 


##### Source Markup
{{
// links to another wiki page
[Page Name](Page-Name)
[Friendly Name](Page-Name)

// create an anchor
{anchor:anchorName}

// link to an anchor
[#anchorName](#anchorName) 
[Page Name#anchorName](Page-Name#anchorName)
[Friendly Name](Page-Name#anchorName)

// links to a specific thread
[discussion:_thread id_](discussion__thread-id_)
[discussion:Friendly Text](_thread-id_)

// links to a specific release
[release:_release id_](release__release-id_)
[release:Friendly Text](_release-id_)

// links to a specific work item
[workitem:_work item id_](workitem__work-item-id_)
[workitem:Friendly Text](_work-item-id_)
}}

{anchor:RenderedLinks}
##### Rendered Markup
[Wiki Formatting](Wiki-Formatting)
[Friendly Text](Wiki-Formatting)

[#RenderedLinks](#RenderedLinks) 
[Wiki Formatting#Basic](Wiki-Formatting#Basic)
[Link to Anchor](Wiki-Formatting#Basic)

[discussion:27](discussion_27)
[discussion:Friendly Text](27)

[workitem:1542](workitem_1542)
[workitem:Friendly Text](1542)