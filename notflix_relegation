-- All content which has been live on our platform for atleast 6 months
with content_to_consider as 
(
select 
	content_id,
	title,
	status,
	date_added,
	datediff(month,date_added,'2022-01-01') as months_live,
	datediff(day,date_added,'2022-01-01') as days_live
from catalogue_data
where 
	status='live' 
	and datediff(month,date_added,'2022-01-01') >=6 
),

-- Getting the views per content_id
content_views as 
(
select 
	cc.content_id,
	count(*) as no_of_views
from content_to_consider cc
join consumption_data cd on cc.content_id = cd.content_id
group by cc.content_id
),

-- Getting the comp rate of every content
content_comp_rate as 
(
select 
	cc.content_id,
	sum(user_duration)*100/sum(content_duration) as comp_perc
from content_to_consider cc
join consumption_data cd on cc.content_id = cd.content_id
group by cc.content_id
),

-- Converting rating to numerical
rating_value as 
(
select 
	usersessionid,
	case
		when rating='AWESOME' then 4.0
		when rating='GOOD' then 3.0
		when rating='BAD' then 2.0
		else 1.0
	end as rating_value
from rating_data
where rating not in ('NOT_RATED','DISMISSED') --where rating != 'NOT_RATED' and rating != 'DISMISSED'
),

-- Getting the avg content rating for each content
content_rating as
(
select 
	cc.content_id,
	cast(avg(rating_value) as decimal(10,2)) as avg_rating,
	count(rating_value) as rating_count
from content_to_consider cc
join consumption_data cd on cc.content_id = cd.content_id
join rating_value rv on cd.usersessionid = rv.usersessionid
group by 
	cc.content_id
)

-- Bringing all the metrics together for each content
select 
	cc.content_id,
	cc.title,
	cc.date_added,
	cc.days_live,
	cv.no_of_views,
	cm.comp_perc,
	cr.avg_rating
from content_to_consider cc
join content_views cv on cc.content_id =cv.content_id
join content_comp_rate cm on cc.content_id =cm.content_id
join content_rating cr on cc.content_id =cr.content_id
where no_of_views > 300


