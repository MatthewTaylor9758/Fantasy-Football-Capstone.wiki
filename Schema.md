# Users

| Column Name | Data Type | Details |
| ----------- | --------- | ------- |
| id | integer |not null, primary key, unique, indexed |
| email | string | not null, unique |
| username | string | not null, unique |
| password | string | not null |
| createdAt | datetime | not null |
| updatedAt | datetime | not null |

<ul>
<li>Users have many teams.</li>
<li>Users have one league.</li>
</ul>

# Leagues

| Column Name | Data Type | Details |
| ----------- | --------- | ------- |
| id | integer | not null, unique, primary key |
| name | string | not null | 
| commish_id | integer | not null |

<ul>
<li>Leagues have many teams.</li>
<li>Leagues belongTo one user</li>
</ul>

# Teams

| Column Name | Data Type | Details |
| ----------- | --------- | ------- |
| id | integer | not null, primary key, unique |
| name | string | not null |
| owner_id | integer | not null |
| league_id | integer | not null |

<ul>
<li>Teams have many FFSplayers</li>
<li>Teams belongTo one league</li>
</ul>

# Players

| Column Name | Data Type | Details |
| ----------- | --------- | ------- |
| id | integer | not null, unique, primary key |
| fullName | string | not null, unique |
| firstName | string | not null |
| lastName | string | not null |
| nflTeam | string | not null |
| position | string | not null |
| height | string | not null |
| weight | integer | not null |
| dob | string | not null |
| college | string | not null |
| available | boolean | not null |

#FFSPlayers

| Column Name | Data Type | Details |
| ----------- | --------- | ------- |
| id | integer | not null, unique, primary key |
| player_id | integer | not null |
| team_id | integer | not null |

<ul>
<li>FFSplayers belongTo one team</li>
</ul>
