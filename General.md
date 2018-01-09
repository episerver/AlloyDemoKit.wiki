
## Basic Setup

- Set up all System Requirements
  - [http://world.episerver.com/documentation/Items/System-Requirements/System-Requirements---EPiServer/](http://world.episerver.com/documentation/Items/System-Requirements/System-Requirements---EPiServer/)
- Set up your own Find index and update web.config accordingly  (Alloy Demo Kit won&#39;t run unless this is in place)
  - [http://find.episerver.com/](http://find.episerver.com/)
- Obtain and add a new license to the root directory
  - [http://license.episerver.com](http://license.episerver.com)

- If you want to IIS for the web server follow the steps below. Otherwise if using VS skip ahead to the next major bullet
  - Change the root folder access security settings to allow IUSR and IIS\_IUSRS access
  - Create a new site in IIS and point it at the root folder location
    - Set up a site binding and related URL
      - Ensure you have a site binding entry that catches all other incoming traffic to that domain

[image]

-
  -
    - Add a similar entry to your hosts file if you want to fake the DNS
      - [http://www.howtogeek.com/howto/27350/beginner-geek-how-to-edit-your-hosts-file/](http://www.howtogeek.com/howto/27350/beginner-geek-how-to-edit-your-hosts-file/)
  - Update setting in the administration interface under Config~Manage Websites. Update both sites!
    - For example,
      - alloy.com
      - microsite.alloy.com

[image]

-
  - Navigate to the Application Pools in IIS, select the app pool you just created, and change 'Load User Profile' to true

[image]

-
  - Additional info and options for why/how:
    - [http://blogs.msdn.com/b/sqlexpress/archive/2011/12/09/using-localdb-with-full-iis-part-1-user-profile.aspx](http://blogs.msdn.com/b/sqlexpress/archive/2011/12/09/using-localdb-with-full-iis-part-1-user-profile.aspx)
- Configure Google Analytics account
- Configure Social Reach account(s)
- Optionally…
  -
    - If you want the LanguageManager to work you need to set up your own related Microsoft Translotor account. See [http://world.episerver.com/add-ons/episerver-languages/configuring-auto-translation/](http://world.episerver.com/add-ons/episerver-languages/configuring-auto-translation/)for more information

-
  -  To make the second site available in IIS Express so that when you select the URL it loads as expected:**
    - Open %USERPROFILE%\Documents\IISExpress\config\applicationhost.config in a text editor. Find the entry similar to the following:

            <site name='EPiServerSite2' id='14'>

                <application path='/' applicationPool='Clr4IntegratedAppPool'>

<virtualDirectory path='/' physicalPath='C:\EPiServer\AlloyDemoKit\src\AlloyDemoKit' />

                </application>

                <bindings>

                    <binding protocol='http' bindingInformation='\*:51481:localhost' />

                    <binding protocol='http' bindingInformation='\*:51482:localhost' />

                </bindings>

            </site>

-
  -
    - And add the second binding highlighted above to enable more hosts for the same IIS Express site.

## Logins

- Admin user
  - U: epiadmin
  - P: 3p!Pass
- News editor
  - U: nancy
  - P: 3p!Pass
  - Notes: Limited access to News and Events area of site and Blocks/Media area, various top navigation menus removed, no ability to publish.
- Product editor
  - U: peter
  - P: 3p!Pass
  - Notes: Limited access to Product areas of site and Blocks/Media area, various top navigation menus removed, no ability to publish.

**Enjoy!!!**