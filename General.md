# Alloy Demo Site

_Updated to update 184 as of 20 October 2017_

_Updated to update 151 as of 20 February 2017_

_The site now uses a SQL Server LocalDB version 2016 database. However, the 2012 (v11.0) database is still available in the App\_Data folder with the name &#39;EPiServerD\_aefc3fcd&#39; and can be used by following these steps:_

1. 1)_Alter connectionStrings section in web.config so that it points to the v11.0 database:_

&lt;add name=&quot;EPiServerDB&quot; connectionString=&quot;Data Source=(LocalDb)\MSSqlLocalDB;AttachDbFilename=|DataDirectory|EPiServerDB\_aefc3fcd.mdf;Initial Catalog=alloydemokit;Connection Timeout=60;Integrated Security=True;MultipleActiveResultSets=True&quot; providerName=&quot;System.Data.SqlClient&quot; /&gt;

1. 2)_Change version in entityFramework section to v11.0_
2. 3)_Update the database to the latest schema  by using the Update-EpiDatabase function after updating to the latest Episerver packages. See the &#39;Updating configuration and database schemas&#39; section on the page_ [https://world.episerver.com/documentation/Items/Installation-Instructions/Installing-Episerver-updates/](https://world.episerver.com/documentation/Items/Installation-Instructions/Installing-Episerver-updates/) _for more information_

_Updated to latest version 10.2 available as of 5 December, 2016_

_This is now targeting .NET Framework 4.6.1 and using MVC 5_

## Disclaimer

- Completely unsupported. However, a great starting point. If anything is unclear Google is your best friend.

## Add-ons

- Google Analytics
- Social Reach
- Projects
- Languages
- Find
- MenuPin
- Carousel
- RSS Reader
- Blog
- Tree Icons
- Live Monitor
- Styles Properties
- SocialFeedBlock to show Twitter, LinkedIn, Facebook feeds
- Apple Watch Display Channel
- Geta SEO Sitemaps
- Possible Robots.txt Handler
- Employee search and listing
- Location finder
- Style and Script page extensions
- TedGustaf Google Maps Editor
- Weather Block
- Episerver Forms
- Parking Block
- Sql Localization Provider
- More!?

Note:  Due to known problem trying to install another connector, it was deemed easier to have no Marketing Automation connectors and let the developer decide which one they wanted to install.

## Currently Not Supported Add-ons

Due to incompatibility with version 10 some add-ons are currently missing or will no longer be supported

- PowerSlice
- Content Collaboration
- Instant Templates
- Version Checker
- SiteAttention SEO
- Visitor Group Usage

## Configs

- Personalized Dashboards and workspace in the editorial interface for all users
- Various visitor groups
  - **oo** Both &quot;Interested in Alloy Track&quot; and &quot;Interested in Newsletter&quot; have personalized content on home page and are category based so viewing the right content 1-2 times will show personalization in effect with ease.
  - **oo** Others as well
- Limited pages available below &quot;News Page&quot; type
  - **oo** Try creating a page under &quot;Press releases&quot;
- Several additional languages and fallbacks for each non-English
- SITE TEMPLATES area with second skeleton site and various configs to make your life better
  - **oo** Great for personalized customer demos
- Workflows
  - **oo** Setting a page as &quot;Ready to Publish&quot; under Press Releases will kick off a workflow for approval by Administrators or ContentEditors (e.g. epiadmin)
  - **oo** Additional workflow configs also enabled for pages under Products
  - **oo** Note, may not work for Azure Websites
- Content collaboration conversations between epiadmin and nancy if you select About Us~News and Events~Press Releases
- Simple Alloy Track Mobile Campaign in Projects
- Additional forms
- Additional categories that are applied to various pages
- Office Locations page with fake Google Map (99.9999% of people will never ask)
  - **oo** Note, there are blocks available if you want the real item
  - **oo** Using the new Location page type
  - **oo** Now includes a block for your nearest office location
  - **oo** Uses the Google Maps editor for selecting the location
  - **oo** [image]
- Many other general content changes and improvements
- Referral from Twitter Visitor Group
- Twitter feed block shown on home page for visitors referred from Twitter
- PowerSlice moved to left hand side of page for all users
- Geta SEO Sitemaps and Possible Robots.txt CMS Admin configurations
- Disabled Indexing scheduled job to disable all pages being indexed
- Employee location, expertise and search page types
- Change to the second sites URL in administration interface.
  - **oo** See Basic Setup instructions below.
- All pages now contain both a _Scripts_ and _Styles_ tab that you can place your own inline or file linked scripts and css.  These will render in addition to existing site styles so you can override
- There is a new Weather block that uses the references Weather Service project to retrieve live weather data. You will need to supply a city and country name for the service to retrieve that location. Currently it is using openweathermap service.
- Many more!

## New Icons!

Thanks to Mark Everard and the team at Marie Curie for coming up with an icon set that they have open sourced.  If you wind up using these in a live project maybe you may want to donate back to them.

[http://www.markeverard.com/2014/11/17/content-icons-for-episerver/](http://www.markeverard.com/2014/11/17/content-icons-for-episerver/)

## Basic Setup

- Set up all System Requirements
  - **oo** [http://world.episerver.com/documentation/Items/System-Requirements/System-Requirements---EPiServer/](http://world.episerver.com/documentation/Items/System-Requirements/System-Requirements---EPiServer/)
- Set up your own Find index and update web.config accordingly  (Alloy Demo Kit won&#39;t run unless this is in place)
  - **oo** [http://find.episerver.com/](http://find.episerver.com/)
- Obtain and add a new license to the root directory
  - **oo** [http://license.episerver.com](http://license.episerver.com)

- If you want to IIS for the web server follow the steps below. Otherwise if using VS skip ahead to the next major bullet
  - **oo** Change the root folder access security settings to allow IUSR and IIS\_IUSRS access
  - **oo** Create a new site in IIS and point it at the root folder location
    - Set up a site binding and related URL
      - Ensure you have a site binding entry that catches all other incoming traffic to that domain

[image]

-
  -
    - Add a similar entry to your hosts file if you want to fake the DNS
      - [http://www.howtogeek.com/howto/27350/beginner-geek-how-to-edit-your-hosts-file/](http://www.howtogeek.com/howto/27350/beginner-geek-how-to-edit-your-hosts-file/)
  - **oo** Update setting in the administration interface under Config~Manage Websites. Update both sites!
    - For example,
      - alloy.com
      - microsite.alloy.com

[image]

-
  - **oo** Navigate to the Application Pools in IIS, select the app pool you just created, and change &quot;Load User Profile&quot; to true

[image]

-
  - **oo** Additional info and options for why/how:
    - [http://blogs.msdn.com/b/sqlexpress/archive/2011/12/09/using-localdb-with-full-iis-part-1-user-profile.aspx](http://blogs.msdn.com/b/sqlexpress/archive/2011/12/09/using-localdb-with-full-iis-part-1-user-profile.aspx)
- Configure Google Analytics account
- Configure Social Reach account(s)
- Optionally…
  -
    - If you want the LanguageManager to work you need to set up your own related Microsoft Translotor account. See [http://world.episerver.com/add-ons/episerver-languages/configuring-auto-translation/](http://world.episerver.com/add-ons/episerver-languages/configuring-auto-translation/)for more information

-
  - **oo**** To make the second site available in IIS Express so that when you select the URL it loads as expected:**
    - Open %USERPROFILE%\Documents\IISExpress\config\applicationhost.config in a text editor. Find the entry similar to the following:

            &lt;site name=&quot;EPiServerSite2&quot; id=&quot;14&quot;&gt;

                &lt;application path=&quot;/&quot; applicationPool=&quot;Clr4IntegratedAppPool&quot;&gt;

&lt;virtualDirectory path=&quot;/&quot; physicalPath=&quot;C:\EPiServer\AlloyDemoKit\src\AlloyDemoKit&quot; /&gt;

                &lt;/application&gt;

                &lt;bindings&gt;

                    &lt;binding protocol=&quot;http&quot; bindingInformation=&quot;\*:51481:localhost&quot; /&gt;

                    &lt;binding protocol=&quot;http&quot; bindingInformation=&quot;\*:51482:localhost&quot; /&gt;

                &lt;/bindings&gt;

            &lt;/site&gt;

-
  -
    - And add the second binding highlighted above to enable more hosts for the same IIS Express site.

## Logins

- Admin user
  - **oo** U: epiadmin
  - **oo** P: 3p!Pass
- News editor
  - **oo** U: nancy
  - **oo** P: 3p!Pass
  - **oo** Notes: Limited access to News and Events area of site and Blocks/Media area, various top navigation menus removed, no ability to publish.
- Product editor
  - **oo** U: peter
  - **oo** P: 3p!Pass
  - **oo** Notes: Limited access to Product areas of site and Blocks/Media area, various top navigation menus removed, no ability to publish.

**Enjoy!!!**