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
<li>Teams have many taken-players</li>
</ul>

# Taken-Players

| Column Name | Data Type | Details |
| ----------- | --------- | ------- |
| id | integer | not null, primary key, unique |
| name | string | not null, unique |

<ul>
<li>Taken-Players have one team</li>
</ul>
