[Facebook Page Followers Following Count Scraper](https://apify.com/alpha-scraper/facebook-page-followers-following-count-scraper?fpr=data)

---

# 🚀 Facebook Page Followers & Following Count Scraper

Extract **followers count, following count, and key metadata from public Facebook pages** quickly and reliably.

The **Facebook Page Followers & Following Count Scraper** helps you collect structured data from Facebook pages using either **page URLs or usernames**.

This actor is ideal for:

- 📊 Social media analytics
- 📈 Influencer research
- 🧠 Competitor analysis
- 📣 Marketing intelligence
- 🤖 Automation workflows
- 📚 Data research

The output is returned as **clean structured data**, ready for dashboards, analytics tools, or automation pipelines.

---

##🔎 Keywords

This actor is optimized for use cases such as:

Facebook page scraper,

Facebook followers scraper,

Facebook page followers count,

Facebook page following count,

Facebook page data scraper,

Facebook page metadata extractor,

Facebook page analytics data,

Facebook page follower statistics,

Facebook page audience size data,

Facebook page profile scraper.

---

## 📊 What Data This Actor Provides

This actor extracts **public metadata from Facebook pages** and returns structured results.

Collected data includes:

- ✔ Facebook page name
- ✔ Facebook page username
- ✔ Facebook page URL
- ✔ Page bio / description
- ✔ Profile picture URL
- ✔ Followers count
- ✔ Following count
- ✔ Formatted follower numbers
- ✔ Formatted following numbers

This information is useful for **analytics, research, automation, and monitoring Facebook page growth.**

---

## 📦 Output Fields Explained

Each output item contains structured Facebook page information.

---

## 🏷️ `page_name`

The official name of the Facebook page.

Example:

```
Lionel Richie
```

This is the title shown publicly on the page.

---

## 👤 `page_username`

The unique username or handle of the Facebook page.

Example:

```
lionelrichie
```

Used in the page URL and helpful for identification.

---

## 🔗 `page_url`

The full Facebook page link.

Example:

```
https://www.facebook.com/lionelrichie
```

Useful for referencing or linking directly to the page.

---

## 📝 `bio`

The public description or summary of the Facebook page.

Example:

```
Official Facebook page of Lionel Richie.
```

Helpful for understanding the page's purpose or brand identity.

---

## 🖼️ `profile_picture_url`

Direct URL of the page's profile image.

Example:

```
https://scontent.xx.fbcdn.net/profile.jpg
```

Useful for:

- visual previews
- UI integration
- media analysis

---

## 👥 `followers_count`

The **exact number of followers** as a numeric value.

Example:

```
15623840
```

This represents the real follower count and is useful for analytics and calculations.

---

## ➕

## `following_count`

Number of accounts that the page follows.

Example:

```
120
```

This helps analyze networking behavior or engagement strategies.

---

## 📊 `followers_count_formatted`

Human-readable version of the follower count.

Example:

```
15.6M
```

This is easier to display in dashboards or reports.

---

## 📊 `following_count_formatted`

Formatted version of the following count.

Example:

```
120
```

Helps maintain consistent formatting across results.

---

## ✨ Features & Overview

### ⚡ Flexible Input Options

You can provide:

- ✔ Facebook page URLs
- ✔ Facebook usernames
- ✔ Both together in the same run

---

### 📊 Clean Structured Data

Results are returned in **machine-readable format**, perfect for:

- dashboards
- analytics tools
- marketing platforms
- automation systems

---

### 🚀 Bulk Page Processing

Process **many Facebook pages in a single run** to save time and resources.

---

### 📈 Audience Size Insights

Quickly discover:

- page popularity
- audience size
- follower growth potential

---

### 🤖 Automation Ready

Perfect for automation systems like:

- marketing pipelines
- data collection tools
- research workflows

---

## 🧾 Input Example

You can start the actor using different input formats.

---

## Example — Using Page URLs

```
{
  "startUrls": [
    {
      "url": "https://www.facebook.com/LionelRichie"
    },
    {
      "url": "https://www.facebook.com/BillGates"
    }
  ]
}
```

---

## Example — Using Usernames

```
{
  "usernames": [
    "katyperry",
    "neymarjr",
    "RobertDowneyJr"
  ]
}
```

---

## Example — Using Both :

```
{
    "startUrls": [
        {
            "url": "https://www.facebook.com/LionelRichie"
        },
        {
            "url": "https://www.facebook.com/BillGates"
        }
    ],
    "usernames": [
        "katyperry",
        "neymarjr",
        "RobertDowneyJr"
    ]
}
```

---

# 📤 Output Example

Example result from the dataset:

```
[
  {
    "page_name": "Lionel Richie",
    "page_username": "LionelRichie",
    "page_url": "https://www.facebook.com/LionelRichie",
    "bio": "Lionel Richie. 6,343,485 likes · 24,916 talking about this. ✨ @americanidol | Follow my design journey: @lionelrichiehome | Fragrance🌱 “Hello by Lionel...",
    "profile_picture_url": "https://scontent-lhr6-1.xx.fbcdn.net/v/t1.6435-1/55831562_2071343859586784_2090280129635811328_n.jpg?stp=dst-jpg_tt6&cstp=mx1092x1092&ctp=s720x720&_nc_cat=110&ccb=1-7&_nc_sid=3ab345&_nc_ohc=ncMnce9fKxIQ7kNvwFgUOol&_nc_oc=AdlcXhnZ8_bYM8aPsr9BljRCjvsiTSLMsIk6poOdCufFqDCt_74ubmhC5DvK5oEuULQ&_nc_zt=24&_nc_ht=scontent-lhr6-1.xx&_nc_gid=T3TBEmvjk6qLGOybrrBn1Q&_nc_ss=8&oh=00_AfwQRInenGAl8YrxsQx1dhc2jIbhUE3LQxIpqOILC8ihHQ&oe=69DDA593",
    "followers_count": "6300000",
    "following_count": "55",
    "followers_count_formatted": "6.3M",
    "following_count_formatted": "55"
  },
  {
    "page_name": "Bill Gates",
    "page_username": "BillGates",
    "page_url": "https://www.facebook.com/BillGates",
    "bio": "Bill Gates. 41,785,239 likes · 21,879 talking about this. Chair, Gates Foundation\nFounder, Breakthrough Energy",
    "profile_picture_url": "https://scontent-lhr6-1.xx.fbcdn.net/v/t39.30808-1/484083741_1235637024593894_3405130113333440975_n.jpg?stp=dst-jpg_tt6&cstp=mx1773x1773&ctp=s720x720&_nc_cat=110&ccb=1-7&_nc_sid=3ab345&_nc_ohc=acM67jw-0zsQ7kNvwGeh0SL&_nc_oc=AdkSeXEUYKbBSsfF3Wsq_csfIWedKh761TxyqPgEIF7UCxPXYahPJYiI6aFTbi8AeWg&_nc_zt=24&_nc_ht=scontent-lhr6-1.xx&_nc_gid=k_Nhz0w01tJtizWO2ATMrg&_nc_ss=8&oh=00_Afw5MXkwVoWkUrVsvzDtOhht06evQ_rc2wKVNjLjxsgrLw&oe=69BC1B0A",
    "followers_count": "41000000",
    "following_count": "85",
    "followers_count_formatted": "41M",
    "following_count_formatted": "85"
  },
  {
    "page_name": "Katy Perry",
    "page_username": "katyperry",
    "page_url": "https://www.facebook.com/katyperry",
    "bio": "Katy Perry. 69,875,076 likes · 30,127 talking about this. linktr.ee/katyperry",
    "profile_picture_url": "https://scontent-lhr8-1.xx.fbcdn.net/v/t39.30808-1/579195352_1442299890599411_7640164030073779931_n.jpg?stp=dst-jpg_tt6&cstp=mx2048x2048&ctp=s720x720&_nc_cat=111&ccb=1-7&_nc_sid=3ab345&_nc_ohc=eaap8c7A7kIQ7kNvwEh4W13&_nc_oc=AdkhpocmmRE8WcaEh2y8_Pg2eN8YlbXRdsS3IsnLi5XVusvbIIt_jca8dy7oTZ7B6oo&_nc_zt=24&_nc_ht=scontent-lhr8-1.xx&_nc_gid=ItKsHrRLT3KRZILhjkqRhw&_nc_ss=8&oh=00_AfxlzPNCnLUqBpqMtlwBl_aKm3Ch7-7aDTtTPI1tGEQheg&oe=69BC296B",
    "followers_count": "69000000",
    "following_count": "17",
    "followers_count_formatted": "69M",
    "following_count_formatted": "17"
  },
  {
    "page_name": "Neymar Jr.",
    "page_username": "neymarjr",
    "page_url": "https://www.facebook.com/neymarjr",
    "bio": "Neymar Jr. 91,655,031 likes · 239,321 talking about this. I love Football ❤️⚽️\nwww.neymarjr.com\nhttps://blaze.com",
    "profile_picture_url": "https://scontent-lhr8-2.xx.fbcdn.net/v/t39.30808-1/624942698_1522908719395617_7933530526631886300_n.jpg?stp=dst-jpg_tt6&cstp=mx1080x1080&ctp=s720x720&_nc_cat=103&ccb=1-7&_nc_sid=3ab345&_nc_ohc=ppuuB2S6LeIQ7kNvwEO-ji0&_nc_oc=Adli2RTWlm0qPC48DEvkjQwlQzuRTjsfrYmg_3OyiTv9t6iSZUZlgKO7eUi0TeeZVL8&_nc_zt=24&_nc_ht=scontent-lhr8-2.xx&_nc_gid=X8vB2X7OecYnD46Nsn72Jw&_nc_ss=8&oh=00_AfyMjj6UHeg1e5pZpUqSvTL1IkQUr7SHUz8Lg7-TuEJnvg&oe=69BBFFDF",
    "followers_count": "91000000",
    "following_count": "39",
    "followers_count_formatted": "91M",
    "following_count_formatted": "39"
  },
  {
    "page_name": "Robert Downey Jr",
    "page_username": "RobertDowneyJr",
    "page_url": "https://www.facebook.com/RobertDowneyJr",
    "bio": "Robert Downey Jr. 38,581,321 likes · 3,895 talking about this. The Official Page of Robert Downey Jr.",
    "profile_picture_url": "https://scontent-lhr8-1.xx.fbcdn.net/v/t1.6435-1/142836521_253505912798853_5330703735152789451_n.jpg?stp=dst-jpg_tt6&cstp=mx960x960&ctp=s720x720&_nc_cat=107&ccb=1-7&_nc_sid=3ab345&_nc_ohc=fHD_13RelMkQ7kNvwF_NGJ8&_nc_oc=AdmyQkjEVSVP3RXtv7meKiZh5tnQqdIGyJQ4V2P84a3OvJRXR5phMAdqiYB0njEijYg&_nc_zt=24&_nc_ht=scontent-lhr8-1.xx&_nc_gid=sCQNRYgMWDaXAqr-OMSxrQ&_nc_ss=8&oh=00_AfwP5xyNvmCzn-29q1GYVsUaxVmjoLcUzcqVM5PXYYtEdA&oe=69DDCE22",
    "followers_count": "38000000",
    "following_count": "7",
    "followers_count_formatted": "38M",
    "following_count_formatted": "7"
  }
]
```

Each item represents **one Facebook page.**

---

# 💡 Benefits & Advantages

- Using this actor provides several advantages.

---

### 📊 Social Media Analytics

- Analyze Facebook page popularity using follower statistics.

---

### 📈 Competitor Monitoring

- Track audience size across competitor pages.

---

### 📣 Influencer Discovery

- Identify high-follower pages for marketing campaigns.

---

### 🤖 Automation Integration

Integrate data into:

- dashboards
- CRM systems
- analytics platforms
- data pipelines

---

### ⏱️ Save Time

- Automates manual Facebook page research.

---

# 🧑‍💻 Best Practices

- Follow these tips for best results.

---

### ✔️ Use Clean Page URLs

Correct example:

```
https://www.facebook.com/katyperry
```

Avoid adding unnecessary parameters.

---

### ✔️ Use Proper Username Format

Correct:

```
katyperry
```

Avoid:

```
facebook.com/katyperry
```

---

### ✔️ Process Multiple Pages

You can analyze **dozens or hundreds of pages per run**.

---

### ✔️ Review Results

Always verify output data for accuracy and completeness.

---

## ⚠️ Possible Errors & How to Avoid Them

---

## ❌ Invalid Facebook Page

- If the page does not exist, data cannot be extracted.

Example:

```
facebook.com/nonexistentpage
```

Solution:

- ✔ Verify the page exists.

---

## ❌ Incorrect Username

- Wrong input format may cause issues.

Correct:

```
katyperry
```

Incorrect:

```
facebook.com/katyperry
```

---

## ❌ Page Visibility Restrictions

Some Facebook pages limit publicly visible information.

- In these cases certain fields may return:

```
N/A
```

---

## ❌ Temporary Access Restrictions

- Occasionally access may be temporarily limited.

Solution:

- ✔ Run the actor again later.

---

## 🌍 Use Cases

- This actor supports many professional workflows.

---

### 📊 Social Media Monitoring

- Track follower numbers across multiple Facebook pages.

---

### 📈 Competitor Analysis

- Compare audience sizes of competing brands.

---

### 📣 Influencer Marketing

- Find Facebook pages with large audiences.

---

### 🧠 Market Research

- Analyze page descriptions and follower statistics.

---

### 📚 Academic Research

- Collect structured Facebook page data for studies.

---

## 📁 Dataset Export Options

After the actor run finishes, you can export data in multiple formats.

- Supported formats:
- ✔ JSON
- ✔ CSV
- ✔ Excel
- ✔ XML

This allows easy integration with analytics tools.

---

## ❓ Frequently Asked Questions

### Can I scrape multiple Facebook pages?

- Yes. You can provide **multiple page URLs or usernames** in one run.

---

### Do I need Facebook login?

- No login is required to collect publicly available page data.

---

### Can I use this data in dashboards?

- Yes. The structured output is perfect for **data visualization tools and analytics platforms.**

---

### Does it support usernames and URLs?

- Yes. Both formats are supported.

---

## ⭐ Why Choose This Actor

- ✔ Extract Facebook page follower counts
- ✔ Collect Facebook page metadata
- ✔ Supports usernames and URLs
- ✔ Structured dataset output
- ✔ Automation-friendly results
- ✔ Designed for analytics and research

---

## 🚀 Start Extracting Facebook Page Data

Provide **Facebook page URLs or usernames**, run the actor, and instantly receive structured **Facebook page follower and metadata insights**.

Perfect for **marketing intelligence, social media analytics, and automation workflows.**

---

# Here my another actors :

## Youtube Iteams:

- [🎶 Youtube Audio Downloader (Video/Shorts)](https://console.apify.com/actors/lTUPL4gmLTDNXBeWw/source)
- [Youtube Video Downloader Advanced](https://console.apify.com/actors/XOpQsUkgGZLGSCJd0/source)
- [Youtube Video Downloader ( Soundless )](https://console.apify.com/actors/gFsczW1QplIquv9eL/source)
- [Youtube Video Downloader](https://console.apify.com/actors/9kZQcUlHZRKp1ilZA/source)
- [Youtube Video Details Scraper](https://console.apify.com/actors/On4VfiWjGnT79clm1/source)
- [Youtube Transcript Ninja (Subtitles)](https://console.apify.com/actors/eWrsJHhdeEbVHChpX/source)
- [Youtube Thumbnails Downloader & Scraper](https://console.apify.com/actors/YShot3wkL0HJdRkD0/source)
- [Youtube Tags or Hashtags Scraper](https://console.apify.com/actors/O1FU99ID2ccR5wcS8/source)
- [Youtube Tags Scraper](https://console.apify.com/actors/1wVokAhQLbbeeFVfR/source)
- [Youtube Shorts Scraper lite](https://console.apify.com/actors/bOyWDt1IbXZsadWRp/source)
- [Youtube Shorts Downloader Pro](https://console.apify.com/actors/bN1AjNRMops81rGkg/source)
- [Youtube Shorts Comments Scraper](https://console.apify.com/actors/ON1C4qgHaEQEhhEmI/source)
- [Youtube Community Posts Scraper](https://console.apify.com/actors/X38E51BParHFNaCw1/source)
- [Youtube Channel Id Scraper Pro](https://console.apify.com/actors/2uuIEovgGHcYjEKyN/source)
- [Youtube Video Transcript  Scraper ( Subtitles )](https://console.apify.com/actors/IEmSN6FkNn0tw10BA/source)
- [Youtube Video Comments Scraper](https://console.apify.com/actors/URh4zBT1aesfE8QKc/source)
- [Youtube Shorts Scraper  Pro](https://console.apify.com/actors/G4McyHJJzc2TbUSo6/source)
- [Youtube Shorts Scraper](https://console.apify.com/actors/XP0WgKweF1M83FnmR/source)
- [Youtube Channel Scraper](https://console.apify.com/actors/ufMZfwMgyHeaoDdAd/source)
- [YouTube Video Description Extractor](https://console.apify.com/actors/Xqae3CmxqT3HfHaJ5/source)
- [YouTube Hashtag Scraper](https://console.apify.com/actors/d4bYqQ0LWuczEgumx/source)
- [YouTube Description Scraper pro](https://console.apify.com/actors/OVymx0bku0C8gowB0/source)
- [YouTube Comments Scraper | Pay Per Result](https://console.apify.com/actors/ict6AecoJ85T4RthZ/source)
- [YouTube Channel ID Scraper](https://console.apify.com/actors/P9XlG8ylMGqfoelOg/source)

## Tiktok Iteams:

- [Tiktok Video Downloader](https://console.apify.com/actors/dlyQGIrqOracdqOeb/source)
- [Tiktok Video Details Scraper Pro](https://console.apify.com/actors/kZMMAHBehLOdG2FBb/source)
- [Tiktok Profile Scraper](https://console.apify.com/actors/C9mdCvPs7mDV8AYdd/source)
- [TikTok Video Scraper](https://console.apify.com/actors/7NjipRJbS73X9Io90/source)
- [TikTok Profile Videos Scraper](https://console.apify.com/actors/F6ar6Hu5STLp5mdAf/source)
- [TikTok Profile Scraper pro](https://console.apify.com/actors/3fmkMmoCBQ4SBIIAN/source)
- [TikTok Audio Downloader 🎵](https://console.apify.com/actors/jHipu7fQihSVhBE3x/source)

## Snapchat Iteams:

- [Snapchat Video Downloader (Spotlight )](https://console.apify.com/actors/yKz99HNmn4AgmhPOf/source)
- [Snapchat Video  Details Scraper (Spotlight)](https://console.apify.com/actors/fyV48EkRqcNoeq2kH/source)
- [Snapchat Followers Scraper](https://console.apify.com/actors/PxBiNYw0mgZOagGyD/source)
- [Snapchat Profile     Scraper](https://console.apify.com/actors/siCUsZdm6xmc3g7HF/source)
- [Snapchat Profile Scraper  Mini](https://console.apify.com/actors/qhkQO51Cv6iHJxdAs/source)

## Instagram Iteams:

- [Instagram video Downloader + Scraper](https://console.apify.com/actors/zIpixF6ZjlbelQDrY/source)
- [Instagram Video Downloader (Soundlss)](https://console.apify.com/actors/QQkJuhIQp4pexakls/source)
- [Instagram Thumbnail Scraper Video & Reels](https://console.apify.com/actors/z8JOosBY8hlqiUthl/source)
- [Instagram Reels  Downloader](https://console.apify.com/actors/VRbovYCWXTZXuVaN2/source)
- [Instagram Profile URL to Username Converter & Extractor](https://console.apify.com/actors/FOApkedA1VuG6ncno/source)
- [Instagram Profile Scraper](https://console.apify.com/actors/5dvorBkg7ccX95wAg/source)
- [Instagram Post Videos Downloader](https://console.apify.com/actors/h95ZexZ0ifOX4JEYQ/source)
- [Instagram Followers Scraper](https://console.apify.com/actors/c55pdH9mCE02sj7Dg/source)
- [Instagram Audio Downloader](https://console.apify.com/actors/MQRNuEHUqKreEi8gI/source)
- [Instagram Video Scraper + Downloader](https://console.apify.com/actors/63Z5eSy3IxgdIEYOX/source)
- [Instagram Video  scraper Advanced](https://console.apify.com/actors/79ng2nukXLzUn0aWg/source)
- [Instagram Video Details  scraper](https://console.apify.com/actors/VLyBXSwQpHTFwUcds/source)
- [Instagram Reels Details scraper](https://console.apify.com/actors/oGR3xfeXTuIirhdlZ/source)
- [Instagram Followers Scraper Pro](https://console.apify.com/actors/MqW3EtUZXm6OHdvcI/source)

## Facebook Iteams:

- [Facebook reels Downloader  (Separate audio or video)](https://console.apify.com/actors/nuvIRaMeRIzz3cfxK/source)
- [Facebook Video Downloader advanced](https://console.apify.com/actors/2SU8ZuABbAVFNKMZa/source)
- [Facebook Video Details Scraper Advanced](https://console.apify.com/actors/umYouAXm92472jIdY/source)
- [Facebook Video Details Scraper](https://console.apify.com/actors/cQi4k63arffL6Cn0m/source)
- [Facebook Transcript & Subtitle scraper](https://console.apify.com/actors/hMNe1QYDOtcTc95qI/source)
- [Facebook Thumbnail Downloader Video & Reels](https://console.apify.com/actors/9SmYiqGTUia29Yd1Y/source)
- [Facebook Reels Downloader Advanced](https://console.apify.com/actors/3Zdnp9TnvltdoC44T/source)
- [Facebook Reels Details Scraper  Best and  Affordable](https://console.apify.com/actors/nuzr418MKJltywrCh/source)
- [Facebook Reels Details Scraper](https://console.apify.com/actors/OGBA89e5Ki6Y5amko/source)
- [Facebook Page Details Scraper](https://console.apify.com/actors/PL9nP9BrKDSsKwSZF/source)
- [Facebook Audio Downloader](https://console.apify.com/actors/uVrcf4OJ9VW8iCybQ/source)

## Amazon Iteams:

- [Amazon Search Scraper](https://console.apify.com/actors/YcgJR1WP1cHJhHzvH/source)
- [Amazon Product Details Scraper](https://console.apify.com/actors/1twpltijc10KFaVeb/source)