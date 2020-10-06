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
<li>Users have one team(for now).</li>
</ul>

# Teams

| Column Name | Data Type | Details |
| ----------- | --------- | ------- |
| id | integer | not null, primary key, unique |
| name | string | not null |

<ul>
<li>Teams have many players</li>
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

