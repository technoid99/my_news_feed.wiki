## 📰 Turn Google News searches into RSS Feeds

1. Create a browser bookmark.
2. Paste this into the URL field:

```javascript
javascript:(function(){let url=window.location.href;if(url.includes('news.google.com/')){url=url.replace('news.google.com/','news.google.com/rss/');navigator.clipboard.writeText(url).then(()=>alert('RSS URL copied to clipboard!')).catch(err=>console.error('Copy failed',err));}else{alert('Not a Google News page.');}})();

3. Go to [Google News](https://news.google.com/), run a search, and click the bookmarklet.
4. It copies the RSS URL into your clipboard.