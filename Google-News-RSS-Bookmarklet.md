## 📰 Turn Google News searches into RSS Feeds

1. Create a browser bookmark (save it anywhere, but I recommend the Favourites bar)
2. Name it meaningfully like `Get GNews RSS URL`.
3. Paste this into the URL field:

```
javascript:(function(){let url=window.location.href;if(url.includes('news.google.com/')){url=url.replace('news.google.com/','news.google.com/rss/');navigator.clipboard.writeText(url).then(()=>alert('RSS URL copied to clipboard!')).catch(err=>console.error('Copy failed',err));}else{alert('Not a Google News page.');}})();
```
4. Save the bookmark.

5. Now go to [Google News](https://news.google.com/), run your news search or click on a Topic heading
5. While on your resulting Google News search page, Click the bookmarklet you just created.
6. It copies the RSS URL into your clipboard.

7. Go to your 'my_news_feed' repository and click the Config button in the top right corner, and use the copied URL as your RSS URL.
