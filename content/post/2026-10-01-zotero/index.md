---
title: How much do I read?
author: 'Emaly Vatne'
date: '2026-07-09'
slug: zotero
categories: []
subtitle: ''
summary: 'I am so insane that I connected to a reference manager API to look at how many papers I add to it per day so I can see how much I read :)'
authors: []
lastmod: '2026-10-07T20:57:45-05:00'
projects: []
---

Someone made a comment to me that I read a lot of research. I don't know what threshold constitutes "a lot" but it did make me reflect on just how often I read and how many papers I look at per day. 

If you're unfamiliar (e.g., hopefully some young, budding scientist or undergrad/Master's student is reading this), a reference manager (also called a citation manager) is a software that collects, organizes, formats, and stores metadata for journal articles, books, datasets, and web pages and then can also construct in-text citations and bibliographies into manuscripts. Some of these also have "cite as you write" features where you can connect a reference to the resource in your reference manager and if you change your citation style, such from APA to MLA or something, it changes the reference style throughout your document. For instance, if you find yourself submitting to one journal, getting rejected, and submitting to another that asks for a different citation style, it can save a ton of time (speaking from experience here lol).

Two of the most common reference managers are Zotero and EndNote. I like EndNote for its cite while you write functionality (I just seem to trust it more and find it more user-friendly), but it requires a paid license. On the other hand, Zotero is free (at least for its base storage volume plan) and I use this one for actually storing and reading the papers I come across. I have used it for almost 5 years now and really value my research library on Zotero, which now has over 4000 journal articles, books, and web pages (some are definitely duplicates but that's okay). 

Since I've used Zotero religously for so long, I thought it would be so cool to use it to reflect on just how much I am reading. Again, I don't know exactly at what point it becomes "a lot" and that's not the purpose of this post. I just want to see if I can visualize how much I'm reading. 

It would probably be more appropriate to try to graph how much time I spend reading to answer this question. I unfortunately don't have those data available and Zotero can't necessarily capture that. In lieu of that, I want to just try to present **how many papers I add to Zotero per day** as a proxy for how much I am reading per day. Incredibly, Zotero actually has an API that users can connect to so you can retrieve data about your library and usage.

#### API Connection and Set Up

You can information about the Zotero API and how to get your own API key and library ID in their documentation, which I found to be really easy to follow: https://www.zotero.org/support/dev/web_api/v3/

Here I'll load some libraries and set my library ID, library type, and api key, which are needed to retrieve data from the Zotero API:

```
# ----- set up -----
from pyzotero import Zotero
import pandas as pd
import matplotlib.pyplot as plt
import matplotlib.dates as mdates
library_id = my_library_id
library_type = 'user'
api_key = my_key
```

#### Get Library Items and Details

```
# ----- get library items and store in pandas df -----
zot = Zotero(library_id, library_type, api_key)

# get all items
items = zot.everything(zot.top())

# convert the "data" portion of each Zotero item to a DataFrame
df_items = pd.json_normalize([item["data"] for item in items])
df_items = pd.DataFrame([
    {
        "itemType": item["data"]["itemType"],
        "title": item["data"]["title"],
        "dateAdded": item["data"]["dateAdded"]
    }
    for item in items
])
# df_items.head(5)
```

#### Data Wrangling and Manipulation

Now I'll simply manipulate the dataframe so it has the sum of items (any resource such as a journal article, web page, book, etc) added to my Zotero library for each day. After that, I'll plot that daily sum over time. I chose to filter to only include days after May 13th, 2022 because this marks the start of my Master's program and first sport science internship, which is when I started very deliberately reading consistently.

```
# ----- prep dataframe to plot total items added by date -----
df_items["dateAdded"] = pd.to_datetime(df_items["dateAdded"])

# count items added group by date
items_by_date = (
    df_items
    .assign(date=df_items["dateAdded"].dt.date)
    .groupby("date")
    .size()
    .reset_index(name="items_added")
)
# idk why > 200 were added on 05-13-2022 but exclude them
items_by_date = items_by_date[
    items_by_date["date"] > pd.to_datetime("2022-05-13").date()
]

# ----- plot -----
# double check date is in date format
items_by_date["date"] = pd.to_datetime(items_by_date["date"])

###
fig, ax = plt.subplots(figsize=(14, 5.5))
ax.bar(
    items_by_date["date"],
    items_by_date["items_added"],
    width=2,
    alpha=0.85
)

ax.set_title(
    "Zotero Items Added to My Personal Library",
    fontsize=16,
    fontweight="bold",
    pad=15
)
ax.set_xlabel("Date", fontsize=11)
ax.set_ylabel("Items Added", fontsize=11)

# plot one x-axis label every 3 months
ax.xaxis.set_major_locator(
    mdates.MonthLocator(bymonth=[1, 4, 7, 10], bymonthday=1)
)

# set it to be the full date label (year-month-day)
ax.xaxis.set_major_formatter(
    mdates.DateFormatter("%Y-%m-%d")
)

plt.setp(
    ax.get_xticklabels(),
    rotation=45,
    ha="right"
)

# only put horizontal gridlines
ax.grid(
    axis="y",
    linestyle="--",
    alpha=0.25
)

ax.set_axisbelow(True)

# clean the borders
ax.spines["top"].set_visible(False)
ax.spines["right"].set_visible(False)

# make sure the y-axis starts at 0
ax.set_ylim(bottom=0)

plt.tight_layout()
plt.show()

```

And here is the final plot of daily items added over time:

![Timeline](Timeline.png)

I think this actually presents a really interesting pattern. You can see sporadic spikes on the earlier end of the timeline, but towards the more recent dates, there are less tall peaks but more filled in days (or bars for each day). I think this actually really reflects my growth as a young scientist as well. Early on, I would enter hyperfixation periods where I would add a ton of articles to my library and then enter periods where I wouldn't add many at all. Whereas now/more recently, I add a moderate amount more consistently. This reflects my approach through 2026, where I aimed to read every workday for at last an hour. This usually took place first thing in the morning over a cup of coffee (and in the dark - iykyk. It was unironically my favorite hour of the day). Some days, of course, I had to use that window to actually do work or prepare for thday, but I was really good about reading consistently and found it to be really beneficial. It's cool to see that it's reflected by data I was able to retrieve from the API.

Here's to more reading, learning, growing, and experiencing to come!