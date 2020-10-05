# My API Endpoints

## Users

<ul>
<li>GET 'api/users'</li>
<ul>
<li>Get all users in the database</li>
</ul>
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

## Taken-Players

<ul>
<li>GET 'api/takenPlayers'</li>
<ul>
<li>Gets all of the taken players from the database</li>
</ul>
<li>GET 'api/takenPlayers/:playerId'</li>
<ul>
<li>Gets a single taken player based on the playerId</li>
</ul>
<li>POST 'api/takenPlayers'</li>
<ul>
<li>Adds a new player to the taken players table</li>
</ul>
<li>DELETE 'api/takenPlayers/:playerId'</li>
<ul>
<li>Removes a player from the taken players table</li>
</ul>
</ul>
