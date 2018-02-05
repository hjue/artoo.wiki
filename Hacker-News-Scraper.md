Getting basic data

```
artoo.scrape('td.title:nth-child(3)', {
  title: {sel: 'a'},
  url: {sel: 'a', attr: 'href'}
}, artoo.savePrettyJson);
```

Getting full data

```
artoo.scrape('tr tr:has(td.title:has(a)):not(:last)', {
  title: {sel: '.title a'},
  url: {sel: '.title a', attr: 'href'},
  domain: {
    sel: '.comhead',
    method: function($) {
      return $(this).text().trim().replace(/[\(\)]/g, '');
    }
  },
  score: {
    sel: '+ tr [id^=score]',
    method: function($) {
      return +$(this).text().replace(/ points/, '');
    }
  },
  user: {
    sel: '+ tr a[href^=user]',
    method: function($) {
      return $(this).length ? $(this).text() : null;
    }
  },
  nb_comments: {
    sel: '+ tr a[href^=item]',
    method: function($) {
      var nb = +$(this).text().replace(/ comments/, '');
      return isNaN(nb) ? 0 : nb;
    }
  }
}, artoo.savePrettyJson);

```

Getting more pages
One could easily scrape several pages by using an ajaxSpider.

Example - Downloading the first three pages

```
var scraper = {
  iterator: 'tr tr:has(td.title:has(a)):not(:last)',
  data: {
    title: {sel: '.title a'},
    url: {sel: '.title a', attr: 'href'},
    domain: {
      sel: '.comhead',
      method: function($) {
        return $(this).text().trim().replace(/[\(\)]/g, '');
      }
    },
    score: {
      sel: '+ tr [id^=score]',
      method: function($) {
        return +$(this).text().replace(' points', '');
      }
    },
    user: {
      sel: '+ tr a[href^=user]',
      method: function($) {
        return $(this).length ? $(this).text() : null;
      }
    },
    nb_comments: {
      sel: '+ tr a[href^=item]',
      method: function($) {
        var nb = +$(this).text().replace(' comments', '');
        return isNaN(nb) ? 0 : nb;
      }
    }
  }
};

function nextUrl($page) {
  return $page.find('td.title:last > a').attr('href');
}

artoo.log.debug('Starting the scraper...');
var frontpage = artoo.scrape(scraper);

artoo.ajaxSpider(
  function(i, $data) {
    return nextUrl(!i ? artoo.$(document) : $data);
  },
  {
    limit: 2,
    scrape: scraper,
    concat: true,
    done: function(data) {
      artoo.log.debug('Finished retrieving data. Downloading...');
      artoo.savePrettyJson(
        frontpage.concat(data),
        {filename: 'hacker_news.json'}
      );
    }
  }
);
```

Just change the limit to get more pages and put a throttle parameter not to be too hard on their servers.

