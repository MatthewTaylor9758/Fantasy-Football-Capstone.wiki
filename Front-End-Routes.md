The react components will have the following structure:
```
Root
  BrowserRouter
    Provider
      App
        NavBar
        Main/Form
          SideNavBar
          MyTeamPage/AvailablePlayersPage
        Footer
```
The following Routes will be capable of being rendered:

1. '/'
  This is the splash page that all users will see when they first go to the site
<ul>
<li>NavBar</li>
<li>Main</li>
<li>Footer</li>
</ul>
2. '/login'
  This is the login page that users will see when they click on the login button
<ul>
<li>Form</li>
</ul>
3. '/signup'
  This is the page that users will see when they click on the sign up button
<ul>
<li>Form</li>
</ul>
4. '/myTeam/:id'
  This is the page that users will see once they have logged in. It will have their team info along with some helpful links in the sidebar.
<ul>
<li>NavBar</li>
<li>Main/Sidebar</li>
<li>Footer</li>
</ul>
5. '/players'
  This is the page that users will be taken to when they click on the 'players' link
<ul>
<li>NavBar</li>
<li>Main</li>
<li>Footer</li>
</ul>