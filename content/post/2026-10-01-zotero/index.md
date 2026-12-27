---
title: How much does the Doc read?
author: 'Emaly Vatne'
date: '2026-07-09'
slug: steinsparadox
categories: []
subtitle: ''
summary: 'I am so insane that I connected to a reference manager API to look at how many papers I add to it per day so I can see how much I read :)'
authors: []
lastmod: '2026-10-07T20:57:45-05:00'
projects: []
---

Someone made a comment to me that I read a lot of research. I don't know what threshold constitutes "a lot" but it did make me reflect on just how often I read and how many papers I look at per day. 

If you're unfamiliar (e.g., hopefully some young, budding scientist or undergrad/Master's student is reading this), a reference manager (also called a citation manager) is software that collects, organizes, formats, and shares metadata for journal articles, books, datasets, and web pages and then can also construct in-text citations and bibliographies into manuscripts. Some of these also have "cite as you write" features where you can connect a reference to the resource in your reference manager and if you change your citation style, such from APA to MLA or something, it changes the reference style throughout your document. If you find yourself submitting to one journal, getting rejected, and submitting to another that asks for a different citation style, it can save a ton of time (speaking from experience here lol).

Two of the most common reference managers are Zotero and EndNote. I like EndNote for its cite while you write functionality (I just seem to trust it more and find it more user-friendly), but it requires a paid license. On the other hand, Zotero is free (for its base storage volume plan) and I use this one for actually storing and reading the papers I come across. I have used it for almost 5 years now and really value my research library on Zotero, which now has over 4000 journal articles, books, and web pages (some are definitely duplicates but that's okay). 

Since I've used this religously for so long, I thought it would be so cool to use it to reflect on just how much I am reading. Again, I don't know exactly at what point it becomes "a lot" and that's not the purpose of this post. I just want to see if I can visualize how much I'm reading. 

It would probably be more appropriate to try to graph how much time I spend reading. I unfortunately don't have those data available and Zotero can't necessarily capture that. In lieu of that, I want to just try to present **how many papers I add to Zotero per day** as a proxy for how much I am reading per day. Incredibly, Zotero actually has an API that users can connect to so you can retrieve data about your library and usage.

#### API Connection and Set Up

You can information about the Zotero API and how to get your own API key and library ID in their documentation, which I found to be really easy to follow: https://www.zotero.org/support/dev/web_api/v3/

Here I'll load some libraries and set my library ID, library type, and api key, which are needed to retrieve data from the Zotero API:

```
# ----- set up -----
from pyzotero import Zotero
import pandas as pd
import matplotlib.pyplot as plt
import matplotlib.dates as mdates
library_id = library_id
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

