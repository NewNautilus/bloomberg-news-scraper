[Bloomberg News Scraper](https://apify.com/romy/bloomberg-news-scraper?fpr=data)

Bloomberg News Scraper is an advanced scraper that allows you to access and extract content from Bloomberg News, even for articles that usually require a subscription. This scraper uses bypass techniques to circumvent the "Subscribe now for uninterrupted access" restriction imposed by Bloomberg.

## 🎯 Features

- **Bypass Paywall**: Access articles without a subscription.
- **Scrape Latest News**: Fetch the latest news from Bloomberg.
- **Complete Data Extraction**: Includes title, author, publication date, and full article content.
- **Structured Output Format**: JSON format for easy further analysis.

## 🚀 How to Use

1. **Run the Scraper**: Use the Apify Console or API to run the scraper.
2. **Get Results**: Once scraping is complete, the data will be available in JSON format.

## 📌 Example Output

![Screenshot_20250203_000000.png](https://images.apifyusercontent.com/gbZHXK6bOoO1Q_3dCd2cjay0R5OHapx7q0QEQ6e61no/w:1800/cb:1/aHR0cHM6Ly9pLmltZ2hpcHBvLmNvbS9maWxlcy9qRkg3MzIzUGlvLnBuZw.webp)

```
{
  "id": "2025-02-02/hong-kong-listed-chinese-stocks-brace-for-trump-tariffs-impact",
  "title": "Hong Kong-Listed Chinese Stocks Brace for Trump Tariffs’ Impact",
  "summary": "",
  "secondaryBrands": ["markets"],
  "internalID": "SR16UBT0AFB400",
  "byline": "Abhishek Vishnoi",
  "archived": false,
  "longURL": "https://www.bloomberg.com/news/articles/2025-02-02/hong-kong-listed-chinese-stocks-brace-for-trump-tariffs-impact",
  "shortURL": "https://www.bloomberg.com/news/articles/2025-02-02/hong-kong-listed-chinese-stocks-brace-for-trump-tariffs-impact",
  "authoredRegion": "AMER",
  "primarySite": "markets",
  "brand": "markets",
  "primaryCategory": "Personal Finance",
  "attributor": "bn",
  "published": 1738481712,
  "updatedAt": 1738481712,
  "resourceType": "Story",
  "resourceId": "SR16UBT0AFB400",
  "wordCount": 902,
  "premium": false,
  "readings": [
    {
      "url": "https://assets.bwbx.io/s3/readings/SR16UBT0AFB41738510368020.mp3",
      "voice": "Matthew",
      "durationMs": 330168
    }
  ],
  "type": "article",
  "card": "article",
  "abstract": [],
  "adParams": {
    "dfpTarget": {
      "contextRegion": "Asia",
      "contextTopics": "emerging-markets,brics,stocks,government,personal-finance,well-spent,emerging-markets-economics,global-trade,chief-executive-officer,c-suite,consumer-discretionary,e-commerce,utilities,infrastructure",
      "contextClassification": "politics,finance",
      "contextPeople": "1252249",
      "contextCountry": "CN,HK",
      "contextTagTypes": "Topic",
      "adCode": "bloomberg/markets/article",
      "suid": "SR16UBT0AFB400",
      "currentResource": "Story|SR16UBT0AFB400",
      "ni": "ADVISE,ALTNRG,ASIA,ASIASTK,ASSETMGMT,BUSINESS,CMD,EQUITYKEY,FIN,MARKETS,NRG,NRGEFF,NRGKEY,NRGMARKET,OIL,OILMARKET,POL,TEC",
      "tagr": "",
      "kwl": "biz_generic,biz_saudiaramco,biz_ibm2,biz_vacheron_2021,biz_rolex,biz_vac2022,biz_eyemea2023,biz_googlebrandsafety,biz_workdayus24,biz_workday24,biz_zegnafeb2024,biz_ubsfeb2024,biz_alliancebernstein,biz_workday2024,biz_chase_keyword_exclusion_list_1,biz_microsoftcopilot,biz_BofA-Applied_Publisher_Keyword_Exclusion_list_52924,biz_mercuryjuly_aug_2024,biz_trump,biz_trumpshot,biz_att24,biz_election2024_inv,biz_inflectionai24,biz_chanel102124,biz_richemont,biz_invesco_election2024,biz_bankofamericaemea08162024,biz_chaseunitedcard25,biz_jpm2025,biz_zegna2025",
      "sites": "markets",
      "isWeekend": false,
      "thematic": "markets,financial-advising,c-suite,lifestyle,business,finance,policy-politics,industries,greener-living,alternatives,technology,energy",
      "url": "/2025-02-02/hong-kong-listed-chinese-stocks-brace-for-trump-tariffs-impact",
      "record": ""
    }
  },
  "securityIDs": [],
  "topics": [
    {
      "id": "stocks",
      "name": "Stocks",
      "referringId": "mobile://topics/stocks",
      "links": {
        "self": {
          "href": "/wssmobile/v1/sites/MARKETS/topics/stocks"
        }
      }
    },
    {
      "id": "chief-executive-officer",
      "name": "Chief Executive Officer",
      "referringId": "mobile://topics/chief-executive-officer",
      "links": {
        "self": {
          "href": "/wssmobile/v1/sites/MARKETS/topics/chief-executive-officer"
        }
      }
    }
  ],
  "components": [
    {
      "role": "p",
      "parts": [
        {
          "role": "text",
          "text": "Chinese stocks listed in Hong Kong will come under renewed pressure when they resume trading on Monday following a three-session break, after US President Donald Trump fired the first salvo of his tariff war."
        }
      ]
    },
    {
      "role": "p",
      "parts": [
        {
          "role": "text",
          "text": "Fears of rising levies had already helped push the MSCI China Index into a bear market last month. On Saturday, Trump ordered general tariffs of 25% on Canada and Mexico and 10% on China, to come into effect on Tuesday, while promising a similar move later for the European Union. The Nasdaq Golden Dragon Index fell 3.5% on Friday, marking its worst day in seven weeks. "
        }
      ]
    },
    {
      "role": "p",
      "parts": [
        {
          "role": "text",
          "text": "The new tariffs might curtail China’s products exports, dragging on the country’s already struggling economy. Online merchants such as Alibaba Group Holding Ltd. and Asia’s broader chip industry are more vulnerable than others. China on Sunday vowed countermeasures and said it would file a "
        },
        {
          "role": "anchor",
          "parts": [
            {
              "role": "text",
              "text": "complaint"
            }
          ],
          "links": {
            "self": {
              "href": "/wssmobile/v1/stories/find?url=https%3A%2F%2Fwww.bloomberg.com%2Fnews%2Farticles%2F2025-02-02%2Fchina-vows-measures-to-counter-us-tariffs-threatens-wto-action"
            }
          }
        },
        {
          "role": "text",
          "text": " with the World Trade Organization."
        }
      ]
    },
    {
      "role": "p",
      "parts": [
        {
          "role": "text",
          "text": "“China’s nascent recovery signs could be disrupted,” said "
        },
        {
          "role": "text",
          "text": "Charu Chanana"
        },
        {
          "role": "text",
          "text": ", chief investment strategist at Saxo Markets. The government “will have to strike a balance between responding to domestic and external headwinds,” she added."
        }
      ]
    },
    {
      "role": "p",
      "parts": [
        {
          "role": "text",
          "text": "Trump’s actions potentially mark the beginning of a series of threatened trade attacks, though he has so far scaled back his planned actions against China. An executive order he signed on his first day in office, calling for a series of trade review reports by April 1, could lead to further action. Other Asian economies also may be vulnerable as they account for a significant portion of the increase in US imports in recent years. An exodus of foreign investors from the region’s equities since Trump’s election win, could accelerate."
        }
      ]
    },
    {
      "id": "425839402",
      "role": "image",
      "imageURLs": {
        "default": "https://assets.bwbx.io/images/users/iqjWHBFdfxIU/iNZ0v_OAvKVQ/v3/600x-1.png",
        "large": "https://assets.bwbx.io/images/users/iqjWHBFdfxIU/iNZ0v_OAvKVQ/v3/-1x-1.png"
      },
      "size": "small",
      "credit": "",
      "caption": "",
      "toasterChart": {
        "url": "https://www.bloomberg.com/toaster/v2/charts/e74a5e45e8852c0e1a7c0375bc2c87a7.html?hideTitles=false&brand=markets&webTheme=light&noPadding=true"
      }
    },
    {
      "role": "p",
      "parts": [
        {
          "role": "text",
          "text": "Here are the stocks and sectors likely to react the most to prolonged trade wars and tariffs."
        }
      ]
    },
    {
      "role": "h3",
      "parts": [
        {
          "role": "text",
          "text": "Online Retailers"
        }
      ]
    },
    {
      "role": "p",
      "parts": [
        {
          "role": "text",
          "text": "Trump’s new trade levies include a broadside against e-commerce, with apparent plans to extinguish a long-held tariff exemption for packages worth less than $800. He curtailed so-called de-minimis exemptions for small parcels and packages sent to the US from Canada and China, effectively applying tariffs more widely, though the scope of the measure wasn’t immediately clear."
        }
      ]
    },
    {
      "role": "p",
      "parts": [
        {
          "role": "text",
          "text": "The decision appears to be primarily targeted at reducing duty-free shipments from China, which will hurt online retailers and e-commerce platforms like Alibaba."
        }
      ]
    },
    {
      "role": "p",
      "parts": [
        {
          "role": "text",
          "text": "Goods such as clothing, accessories, home goods, electronics and small durable items from Shein and Temu alone account for 30% of all so-called de-minimis shipments, according to research from Pablo Fajgelbaum at University of California, Los Angeles and Amit Khandelwal at Yale University."
        }
      ]
    },
    {
      "role": "p",
      "parts": [
        {
          "role": "text",
          "text": "Read: "
        },
        {
          "role": "anchor",
          "parts": [
            {
              "role": "text",
              "text": "Trump Tariffs Target Loophole Used by Chinese Online Retailers"
            }
          ],
          "links": {
            "self": {
              "href": "/wssmobile/v1/stories/find?url=https%3A%2F%2Fwww.bloomberg.com%2Fnews%2Farticles%2F2025-02-02%2Ftrump-tariffs-target-loophole-used-by-chinese-online-retailers"
            }
          }
        }
      ]
    },
    {
      "role": "h3",
      "parts": [
        {
          "role": "text",
          "text": "Chips"
        }
      ]
    },
    {
      "role": "p",
      "parts": [
        {
          "role": "text",
          "text": "Semiconductor makers with sales to China, including Taiwan Semiconductor Manufacturing Co. and Samsung Electronics Co., will be in focus as Trump said he’d tax chips — repeating that vow after his meeting Friday with Nvidia Corp. Chief Executive Officer Jensen Huang. "
        }
      ]
    },
    {
      "role": "p",
      "parts": [
        {
          "role": "text",
          "text": "Meanwhile, shares of Chinese chipmakers such as Semiconductor Manufacturing International Corp. may rise, if tariffs are seen fanning the nation’s quest for industrial self-sufficiency. "
        }
      ]
    },
    {
      "role": "p",
      "parts": [
        {
          "role": "text",
          "text": "Read: "
        },
        {
          "role": "anchor",
          "parts": [
            {
              "role": "text",
              "text": "DeepSeek Renews Focus on China’s Self-Reliance Bid: Taking Stock"
            }
          ],
          "links": {
            "self": {
              "href": "/wssmobile/v1/stories/find?url=https%3A%2F%2Fwww.bloomberg.com%2Fnews%2Fterminal%2FSQRRG6T0G1KW"
            }
          },
          "text": "DeepSeek Renews Focus on China’s Self-Reliance Bid: Taking Stock"
        }
      ]
    },
    {
      "role": "p",
      "parts": [
        {
          "role": "text",
          "text": "Chips have been at the center of the ongoing tech rivalry between the US and China, with Washington implementing tighter export controls aimed at limiting the flow of advanced components to China. In response, Beijing has enacted its own restrictions."
        }
      ]
    },
    {
      "role": "p",
      "parts": [
        {
          "role": "text",
          "text": "This back-and-forth is likely to escalate given that Chinese startup DeepSeek’s low-cost artificial intelligence model is being seen by many as a threat to US dominance in the technology."
        }
      ]
    },
    {
      "role": "p",
      "parts": [
        {
          "role": "text",
          "text": "Morgan Stanley strategists including "
        },
        {
          "role": "text",
          "text": "Daniel Blake"
        },
        {
          "role": "text",
          "text": " reiterated caution on semiconductors, hardware, China, Taiwan and Korea in a note dated Feb. 1, citing broader risks from approaching tariffs and potential investigations into China. "
        }
      ]
    },
    {
      "role": "p",
      "parts": [
        {
          "role": "text",
          "text": "“Taiwan and Korea are most exposed in terms of total revenue share from exports to the US. While they are not facing the first phase of tariff announcements, we note the momentum towards both a universal tariff and tariffs on essential goods, including semiconductors,” they said."
        }
      ]
    },
    {
      "role": "h3",
      "parts": [
        {
          "role": "text",
          "text": "Mexico Exposure, Resources "
        }
      ]
    },
    {
      "role": "p",
      "parts": [
        {
          "role": "text",
          "text": "Asian auto stocks with exposure to Mexico, such as Korea’s HL Mando Co. and Kia Corp. will be on investors’ radar. EV bellwether BYD Co., which is looking to build its first Mexican manufacturing plant, will also be in focus. "
        }
      ]
    },
    {
      "role": "p",
      "parts": [
        {
          "role": "text",
          "text": "Mexico’s president on Sunday called for retaliatory tariffs and other non-tariff measures on the US, while opening the door for the two sides to cooperate on security and public health issues."
        }
      ]
    },
    {
      "role": "p",
      "parts": [
        {
          "role": "text",
          "text": "Among other themes at risk, Trump has also threatened to impose tariffs on a wide range of imports in the coming months, including on steel, aluminum, copper, oil and gas, and pharmaceuticals."
        }
      ]
    },
    {
      "role": "h3",
      "parts": [
        {
          "role": "text",
          "text": "Green Energy "
        }
      ]
    },
    {
      "role": "p",
      "parts": [
        {
          "role": "text",
          "text": "Stocks associated with green energy remain vulnerable as Trump has prioritized the production of fossil fuels, reduced the focus on environmental issues, and threatened to review a consumer tax credit designed to encourage electric vehicle usage. "
        }
      ]
    },
    {
      "role": "p",
      "parts": [
        {
          "role": "text",
          "text": "Shares of Korean electric-vehicle battery manufacturers like Samsung SDI Co. and LG Chem Ltd. have dropped more than 25% each since Trump’s election victory on Nov. 5, compounded by already bleak sales forecasts."
        }
      ]
    },
    {
      "role": "p",
      "parts": [
        {
          "role": "text",
          "text": "The outlook is also grim for Chinese solar companies such as Longi Green Energy Technology Co., which have faced scrutiny from the U.S. for years while dominating global markets with lower-priced products."
        }
      ]
    },
    {
      "role": "webview",
      "html": "<table><tr><th class=\"news-rsf-table-string\">Read more about Trump’s tariff war&nbsp;</th></tr><tr><td class=\"news-rsf-table-string\"><p><a href=\"https://www.bloomberg.com/news/articles/2025-02-01/trump-hits-china-canada-mexico-with-tariffs-to-open-trade-war\" title=\"Trump Hits China, Canada, Mexico With Tariffs in Trade War (4)\" itemscope=\"itemscope\" itemprop=\"StoryLink\"><meta itemprop=\"type\" content=\"StoryLink\"><meta itemprop=\"suid\" content=\"SR14S8DWRGG0\">Trump Hits China, Canada, Mexico With Tariffs in Trade War&nbsp;</meta></meta></a></p><p><a href=\"https://www.bloomberg.com/news/articles/2025-01-31/autos-chipmakers-china-stocks-brace-for-impact-as-tariffs-loom\" title=\"Autos, Chipmakers, China Stocks Brace for Impact as Tariffs Loom\" itemscope=\"itemscope\" itemprop=\"StoryLink\"><meta itemprop=\"type\" content=\"StoryLink\"><meta itemprop=\"suid\" content=\"SQZ1MZT0AFB4\">Autos, Chipmakers, China Stocks Brace for Impact as Tariffs Loom</meta></meta></a></p><p><a href=\"https://www.bloomberg.com/news/articles/2025-01-31/as-trump-tariffs-near-world-braces-for-stock-market-spillover\" title=\"As Trump Tariffs Near, World Braces for Stock Market Spillover\" itemscope=\"itemscope\" itemprop=\"StoryLink\"><meta itemprop=\"type\" content=\"StoryLink\"><meta itemprop=\"suid\" content=\"SQYYG7T0G1KW\">As Trump Tariffs Near, World Braces for Stock Market Spillover</meta></meta></a></p><p><a href=\"https://www.bloomberg.com/news/terminal/SR14EGDWX2PS\" title=\"GLOBAL REACT: Trump Tariffs Risk 1.2% US GDP Hit, 0.7% PCE Boost\" itemscope=\"itemscope\" itemprop=\"StoryLink\">Tariffs Seen Disrupting Oil Market, Raising US Pump Prices</a></p></td></tr></table>"
    }
  ],
  "themedImages": [
    {
      "id": "425839402",
      "themes": [
        {
          "id": "white_background",
          "imageURLs": {
            "default": "https://assets.bwbx.io/images/users/iqjWHBFdfxIU/iNZ0v_OAvKVQ/v3/pidjEfPlU1QWZop3vfGKsrX.ke8XuWirGYh1PKgEw44kE/600x-1.png",
            "large": "https://assets.bwbx.io/images/users/iqjWHBFdfxIU/iNZ0v_OAvKVQ/v3/pidjEfPlU1QWZop3vfGKsrX.ke8XuWirGYh1PKgEw44kE/-1x-1.png"
          }
        }
      ]
    }
  ],
  "newsletterToutLabel": "null",
  "isMetered": true,
  "disableAds": false,
  "contentTags": [
    {
      "id": "3890001",
      "type": "Person",
      "derivedScore": 0.35824832922968697,
      "directScore": 0.35824832922968697
    },
    {
      "id": "1782546",
      "type": "Person",
      "derivedScore": 0.4882166725290186,
      "directScore": 0.4882166725290186
    },
    {
      "id": "1252249",
      "type": "Person",
      "derivedScore": 9.138382092808678,
      "directScore": 9.138382092808678
    },
    {
      "id": "trade-war",
      "type": "Topic",
      "derivedScore": 1.169043319627067,
      "directScore": 0.03341540626099191
    },
    {
      "id": "public-health",
      "type": "Topic",
      "derivedScore": 0.20242701371790361,
      "directScore": 0.20242701371790361
    },
    {
      "id": "hardware",
      "type": "Topic",
      "derivedScore": 0.34945480126626804,
      "directScore": 0.34945480126626804
    },
    {
      "id": "artificial-intelligence",
      "type": "Topic",
      "derivedScore": 0.38199085473091804,
      "directScore": 0.38199085473091804
    },
    {
      "id": "startups",
      "type": "Topic",
      "derivedScore": 0.38691523039043263,
      "directScore": 0.38691523039043263
    },
    {
      "id": "renewable-energy",
      "type": "Topic",
      "derivedScore": 0.3976433345058037,
      "directScore": 0.3976433345058037
    },
    {
      "id": "government",
      "type": "Topic",
      "derivedScore": 6,
      "directScore": 0.8199085473091804
    },
    {
      "id": "imports",
      "type": "Topic",
      "derivedScore": 0.9129440731621526,
      "directScore": 0.9129440731621526
    },
    {
      "id": "bear-market",
      "type": "Topic",
      "derivedScore": 0.9683432993316918,
      "directScore": 0.9683432993316918
    },
    {
      "id": "exports",
      "type": "Topic",
      "derivedScore": 1.2033063665142456,
      "directScore": 1.2033063665142456
    },
    {
      "id": "e-commerce",
      "type": "Topic",
      "derivedScore": 1.27981005979599,
      "directScore": 1.27981005979599
    },
    {
      "id": "chief-executive-officer",
      "type": "Topic",
      "derivedScore": 2.0946183608863875,
      "directScore": 2.0946183608863875
    },
    {
      "id": "stocks",
      "type": "Topic",
      "derivedScore": 9.056785192985473,
      "directScore": 9.056785192985473
    },
    {
      "id": "Europe",
      "type": "Region",
      "derivedScore": 0.9178684488216673,
      "directScore": 0.9178684488216673
    },
    {
      "id": "Asia",
      "type": "Region",
      "derivedScore": 9.40881062121885,
      "directScore": 1.0196975026380584
    },
    {
      "id": "TW",
      "type": "Country",
      "derivedScore": 0.875196846475461,
      "directScore": 0.6712979247274007
    },
    {
      "id": "CA",
      "type": "Country",
      "derivedScore": 1.6190643686246922,
      "directScore": 1.6190643686246922
    },
    {
      "id": "MX",
      "type": "Country",
      "derivedScore": 1.7465705240942668,
      "directScore": 1.7465705240942668
    },
    {
      "id": "HK",
      "type": "Country",
      "derivedScore": 3.6696036807831405,
      "directScore": 3.6332843954385803
    },
    {
      "id": "CN",
      "type": "Country",
      "derivedScore": 9.057861413999296,
      "directScore": 9.057861413999296
    },
    {
      "id": "beijing",
      "type": "City",
      "derivedScore": 0.40485402743580723,
      "directScore": 0.40485402743580723
    },
    {
      "id": "los-angeles",
      "type": "City",
      "derivedScore": 0.5538163911361238,
      "directScore": 0.5538163911361238
    },
    {
      "id": "world-trade-organization",
      "type": "Organization",
      "derivedScore": 0.8621174815335912,
      "directScore": 0.8621174815335912
    },
    {
      "id": "washington",
      "type": "Location",
      "derivedScore": 0.42595849454801266,
      "directScore": 0.42595849454801266
    },
    {
      "id": "california",
      "type": "Location",
      "derivedScore": 0.5557509672880759,
      "directScore": 0.5557509672880759
    },
    {
      "id": "051910:KS",
      "type": "Company",
      "derivedScore": 0.10640168835736898,
      "directScore": 0.10640168835736898
    },
    {
      "id": "1211:HK",
      "type": "Company",
      "derivedScore": 0.24903271192402393,
      "directScore": 0.24903271192402393
    },
    {
      "id": "000270:KS",
      "type": "Company",
      "derivedScore": 0.258353851565248,
      "directScore": 0.258353851565248
    },
    {
      "id": "MS:US",
      "type": "Company",
      "derivedScore": 0.36475553992261694,
      "directScore": 0.36475553992261694
    },
    {
      "id": "981:HK",
      "type": "Company",
      "derivedScore": 0.47748856841364756,
      "directScore": 0.47748856841364756
    },
    {
      "id": "NVDA:US",
      "type": "Company",
      "derivedScore": 0.49472388322194866,
      "directScore": 0.49472388322194866
    },
    {
      "id": "2330:TT",
      "type": "Company",
      "derivedScore": 0.523214913823426,
      "directScore": 0.523214913823426
    },
    {
      "id": "005930:KS",
      "type": "Company",
      "derivedScore": 0.6255715793176222,
      "directScore": 0.6255715793176222
    },
    {
      "id": "BABA:US",
      "type": "Company",
      "derivedScore": 1.4722124516355963,
      "directScore": 1.4722124516355963
    },
    {
      "id": "HG1:COM",
      "type": "Commodity",
      "derivedScore": 0.17288075976081604,
      "directScore": 0.17288075976081604
    },
    {
      "id": "CL1:COM",
      "type": "Commodity",
      "derivedScore": 0.17745339430179388,
      "directScore": 0.17745339430179388
    },
    {
      "id": "finance",
      "type": "Classification",
      "derivedScore": 9.064130327106975,
      "directScore": 0
    },
    {
      "id": "energy",
      "type": "Classification",
      "derivedScore": 0.17745339430179388,
      "directScore": 0
    },
    {
      "id": "greener-living",
      "type": "Topic",
      "derivedScore": 0.3976433345058037,
      "directScore": 0
    },
    {
      "id": "c-suite",
      "type": "Topic",
      "derivedScore": 2.0946183608863875,
      "directScore": 0
    },
    {
      "id": "utilities",
      "type": "Topic",
      "derivedScore": 1.2213741699135394,
      "directScore": 0
    },
    {
      "id": "healthcare",
      "type": "Classification",
      "derivedScore": 0.20242701371790361,
      "directScore": 0
    },
    {
      "id": "esg-concerns",
      "type": "Topic",
      "derivedScore": 0.3976433345058037,
      "directScore": 0
    },
    {
      "id": "infrastructure",
      "type": "Topic",
      "derivedScore": 1.2213741699135394,
      "directScore": 0
    },
    {
      "id": "climate-change",
      "type": "Topic",
      "derivedScore": 0.3976433345058037,
      "directScore": 0
    },
    {
      "id": "megacity",
      "type": "Topic",
      "derivedScore": 0.7017957450829686,
      "directScore": 0
    },
    {
      "id": "futures-markets",
      "type": "Topic",
      "derivedScore": 0.26166637093454026,
      "directScore": 0
    },
    {
      "id": "US",
      "type": "Country",
      "derivedScore": 1.597653735260835,
      "directScore": 0
    },
    {
      "id": "personal-finance",
      "type": "Topic",
      "derivedScore": 2.427603690218003,
      "directScore": 0
    },
    {
      "id": "commodity-futures",
      "type": "Topic",
      "derivedScore": 0.26166637093454026,
      "directScore": 0
    },
    {
      "id": "global-trade",
      "type": "Topic",
      "derivedScore": 2.1239761157038513,
      "directScore": 0
    },
    {
      "id": "markets",
      "type": "Classification",
      "derivedScore": 1.8764221343866212,
      "directScore": 0
    },
    {
      "id": "politics",
      "type": "Classification",
      "derivedScore": 9.177906546536525,
      "directScore": 0
    },
    {
      "id": "emerging-markets",
      "type": "Topic",
      "derivedScore": 9.200058227634852,
      "directScore": 0
    },
    {
      "id": "US",
      "type": "Region",
      "derivedScore": 2.8636507306677066,
      "directScore": 0
    },
    {
      "id": "well-spent",
      "type": "Topic",
      "derivedScore": 2.427603690218003,
      "directScore": 0
    },
    {
      "id": "brics",
      "type": "Topic",
      "derivedScore": 9.057861413999296,
      "directScore": 0
    },
    {
      "id": "KR",
      "type": "Country",
      "derivedScore": 0.6787415954688386,
      "directScore": 0
    },
    {
      "id": "materials",
      "type": "Topic",
      "derivedScore": 0.10640168835736898,
      "directScore": 0
    },
    {
      "id": "esg",
      "type": "Topic",
      "derivedScore": 0.3976433345058037,
      "directScore": 0
    },
    {
      "id": "consumer-discretionary",
      "type": "Topic",
      "derivedScore": 1.5159291591874584,
      "directScore": 0
    },
    {
      "id": "emerging-markets-economics",
      "type": "Topic",
      "derivedScore": 2.180656516737216,
      "directScore": 0
    },
    {
      "id": "technology",
      "type": "Classification",
      "derivedScore": 1.2546828688428866,
      "directScore": 0
    }
  ],
  "followAuthorDetails": {
    "enabled": true,
    "authorId": "19683550",
    "authorName": "Abhishek Vishnoi"
  },
  "collections": {
    "record": {},
    "weekend": {}
  }
}
```

## 🛠️ Support

If you encounter any issues or have questions, please reach out via the Apify Console or the Apify community forum.