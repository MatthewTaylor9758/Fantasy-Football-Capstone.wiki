# My API Endpoints

## Users

<ul>
<li>GET 'api/users/:userId'</li>
<ul>
<li>Get a user based on a userId</li>
</ul>
<li>POST 'api/users'</li>
<ul>
<li>Create a new user</li>
</ul>
<li>PUT 'api/users/:userId'</li>
<ul>
<li>Updates the username of the current user</li>
</ul>
<li>DELETE 'api/users/:userId'</li>
<ul>
<li>Deletes a user from the database</li>
</ul>
</ul>

## Teams

<ul>
<li>GET 'api/teams'</li>
<ul>
<li>Get all the teams in the database</li>
</ul>
<li>GET 'api/teams/:teamId'</li>
<ul>
<li>Get a team based on the teamId</li>
</ul>
</ul>

## Leagues

<ul>
<li>GET 'api/leagues/:leagueId'</li>
<ul>
<li>Get a league based on a leagueId</li>
</ul>
<li>POST 'api/leagues'</li>
<ul>
<li>Create a new league/li>
</ul>
<li>PUT 'api/leagues/:teamId'</li>
<ul>
<li>Adds a team to a league</li>
</ul>
<li>DELETE 'api/leagues/:teamId'</li>
<ul>
<li>Removes a team from a league</li>
</ul>
</ul>

## Players

<ul>
<li>GET 'api/players'</li>
<ul>
<li>Gets all of the players from the database</li>
</ul>
<li>GET 'api/players/:playerId'</li>
<ul>
<li>Gets a single player based on the playerId</li>
</ul>
<li>PUT 'api/players/:playerId'</li>
<ul>
<li>Changes a player's 'available' status</li>
</ul>
</ul>

## FFSplayers

<ul>
<li>GET 'api/ffsplayers/:ffsplayerId'</li>
<ul>
<li>Get a ffsplayer based on a ffsplayerId</li>
</ul>
<li>POST 'api/ffsplayers'</li>
<ul>
<li>Create a new ffsplayer</li>
</ul>
<li>PUT 'api/ffsplayers/:ffsplayerId'</li>
<ul>
<li>Updates the team and/or league of the ffsplayer</li>
</ul>
<li>DELETE 'api/ffsplayers/:ffsplayerId'</li>
<ul>
<li>Removes a ffsplayer from the database</li>
</ul>
</ul>