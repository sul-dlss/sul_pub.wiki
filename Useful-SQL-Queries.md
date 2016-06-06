Recent contributions for publications with a Science Wire ID and a PubMed ID:
```SQL
select * from contributions, publications
where publications.pmid is not null and
      publications.sciencewire_id is not null and
      contributions.publication_id = publications.id
order by publications.created_at desc, contributions.author_id asc
limit 30
```

Recent contributions for publications with a Science Wire ID and no PubMed ID:
```SQL
select * from contributions, publications
where publications.pmid is null and
      publications.sciencewire_id is not null and
      contributions.publication_id = publications.id
order by publications.created_at desc, contributions.author_id asc
limit 30
```

### Stats on the seed qualification for smart search

Checking against a prod-db dump, using:
```SQL
select *, count(*) as count
from contributions
where status = 'approved'
group by author_id
order by count desc
```
There are authors with approx:
```
1,300 >= 50 approved contributions (seed publications)
1,500 >= 40 approved contributions (seed publications)
1,800 >= 30 approved contributions (seed publications)
2,300 >= 20 approved contributions (seed publications)
3,700 >= 10 contributions
```
We have a total of approx `50,300` authors in sul-pub now.  So, a seed list requirement of `>= 50` contributions is working for a small minority of authors in sul-pub.

PS. there are about `29,000` authors without any contributions, based on results from
```SQL
SELECT count(*)
FROM authors LEFT JOIN contributions
ON authors.id=contributions.author_id
WHERE contributions.author_id is NULL
```

### Authors with many alternate identities

Find authors with a lot of institution data by looking for how many `start_date` values they have:
```sql
SELECT *, count(*) as count
FROM author_identities
WHERE start_date is not NULL
GROUP BY author_id
ORDER BY count desc
```

### Authors with common last names

To find some common last names:
```sql
SELECT preferred_last_name, count(preferred_last_name) as 'num'
FROM authors
WHERE preferred_last_name is not null
GROUP BY preferred_last_name
ORDER BY count(preferred_last_name) desc
LIMIT 100
```

To find authors with a common last name who have many approved contributions:
```SQL
SELECT a.preferred_first_name, a.preferred_middle_name, a.preferred_last_name, count(c.id) as 'seed_count'
FROM authors as a LEFT JOIN contributions as c
ON a.id=c.author_id
WHERE a.preferred_last_name = 'Wang'
AND c.status = 'approved'
GROUP BY a.id
ORDER BY count(c.id) desc
LIMIT 100
```
