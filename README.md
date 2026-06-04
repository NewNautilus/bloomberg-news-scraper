[Bloomberg News Scraper](https://apify.com/ahmed_jasarevic/bloomberg-news-scraper?fpr=data)

# Bloomberg Full Content & API Scraper

A powerful, high-performance Apify Actor designed to bypass common scraping obstacles and extract **100% of data** from Bloomberg articles. Unlike standard scrapers, this tool hooks directly into Bloomberg's internal Mobile API to deliver comprehensive metadata alongside a perfectly cleaned full-text article body.

## 🚀 Key Features

- **Recursive Deep Extraction:** Never miss a word. Our recursive logic ensures that text hidden inside nested links (anchors), bold tags, or italics is fully captured.
- **Complete API Metadata:** Extracts every single data point provided by the Bloomberg backend—ad parameters, SEO keywords, content tags, market sentiment, and more.
- **Smart Layout:** Optimized JSON structure with the Title and Full Cleaned Content at the top for immediate readability.
- **Anti-Bot Resilience:** Utilizes `got-scraping` with intelligent browser fingerprinting to minimize blocks and "soft-blocks."

---

## 📥 Input

The Actor accepts a JSON object with the following properties:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| **startUrls** | `array` | **Yes** | A list of Bloomberg article URLs to be processed. Supports both raw strings and Apify Request objects. |

**Example Input:**

```
{
  "startUrls": [
    { "url": "https://www.bloomberg.com/news/articles/2026-04-15/asml-raises-2026-sales-forecast-as-ai-demand-fuels-growth" }
  ]
}
```

---

## 📤 Output

The Actor stores results in a Dataset where each item is a detailed JSON object. We prioritize the most important fields at the top, followed by the full raw API dump.

**Output Structure:**

- **id**: Unique internal Bloomberg identifier.
- **title**: The headline of the article.
- **full_content**: The entire article body, cleaned and formatted (no missing words from links).
- **aiSummary**: AI-generated bullet points from the source.
- **byline**: Author information.
- **adParams**: Deep technical data used for advertising/targeting (valuable for SEO analysis).
- **contentTags**: High-quality tags including Topics, Locations, and Companies mentioned.
- **...and more**: Every other field from the original Bloomberg API response (refer to `ne.txt` for the full schema).

**Example Output (Truncated):**

```
{
	"id": "2026-04-15/asml-raises-2026-sales-forecast-as-ai-investment-fuels-growth",
	"title": "ASML Raises 2026 Sales Forecast as AI Demand Fuels Growth",
	"description_full_cleaned": "ASML Holding NV raised its full-year sales forecast as the surge in global artificial intelligence spending fuels semiconductor production and boosts demand for the company’s advanced chipmaking machines.\n\nNet sales will be between €36 billion ($42.4 billion) to €40 billion this year, the Dutch company said in a statement Wednesday. That compares to a previous range of €34 billion to €39 billion.\n\nASML’s customers are racing to ramp up chip production this year to meet demand from big tech companies building out AI capacity. US tech firms have pledged more than half a trillion dollars in capital spending in 2026, and ASML is the only company that makes the advanced lithography machines that are necessary to produce the cutting-edge semiconductors they need.\n\n“We expect in fact that the supply will not meet the demand for the foreseeable future,” Chief Executive Officer Christophe Fouquet said in a video released with the results. “This is creating a strong constraint in the end markets from AI to mobile and PC.”\n\nThe improved outlook was tempered by a weaker-than-expected sales forecast in the second quarter. ASML, Europe’s most valuable company, sees net sales in the second quarter of €8.4 billion to €9 billion. That compares to analyst estimates of €9.07 billion, according to data compiled by Bloomberg.\n\nASML’s shares gained 0.4% to €1,289.40 at 9:11 a.m. in Amsterdam. The stock has risen 40% this year as some of the world’s biggest companies, including Microsoft Corp. and Alphabet Inc., and startups like OpenAI and Anthropic PBC plan to spend trillions of dollars on infrastructure to support AI software. \n\nTo accommodate the boom, ASML customers like chipmakers Taiwan Semiconductor Manufacturing Co. and Samsung Electronics. Co. are investing in production. TSMC in January announced capital spending of as much as $56 billion for this year. South Korean chipmaker SK Hynix Inc. outlined plans to spend about $8 billion on ASML’s cutting-edge tools in a deal that runs through 2027. \n\nASML expects to produce at least 60 of its second-most advanced tools, known as low NA extreme ultraviolet lithography machines, this year. “We’re increasing our move rate really quarter on quarter,” Chief Financial Officer Roger Dassen said in the video, adding that the company can produce at least 80 low NA EUV units in 2027. \n\n“ASML is expanding its capacity but stopped short of committing to 90 EUV low NA for 2027,” Barclays analysts including Simon Coles said in a note. Investors have been preoccupied with potential semiconductor supply constraints in recent months and ASML’s ability to provide tools to keep pace with chipmakers’ demand.\n\nRead More: US Lawmakers Propose Crackdown on Chip Tool Sales to China \n\nThe toolmaker also faces geopolitical headwinds in China, its largest market last year. US lawmakers this month proposed legislation that would curb sales of all of ASML’s deep ultraviolet immersion lithography, or immersion DUV, tools to China and includes banning engineers from servicing tools at certain facilities there.\n\nASML has never been able to sell its most-advanced EUV tools to China due to US restrictions aimed at curtailing Beijing’s technology advances. The Dutch government imposed export controls on some DUV machines to the country in 2024. \n\n“We expect that the bandwidth in our 2026 guidance accommodates potential outcomes of ongoing discussions around export controls,” Fouquet said.\n\nChina accounted for 19% of net system sales in the first quarter, down from 36% in the fourth quarter. The company has previously said it expects China to contribute about 20% of its revenue.\n\nThe company expects its less advanced non-extreme ultraviolet lithography, or non-EUV, business to increase, in contrast to expectations from its most recent outlook.\n\n“The upside seems to be coming mainly in immersion lithography where ASML was previously expecting a decline due to a fall in China sales, but is now expecting an almost flattish trend,” Jefferies International analyst Janardan Menon said in a note. This could partially reflect accelerated buying in anticipation of new US curbs, he added.\n\nASML net sales last quarter rose 13% from a year earlier to €8.77 billion, meeting analyst estimates. South Korea was ASML’s largest market in the period. Net income was up 17% to €2.76 billion. \n\nWednesday’s report didn’t include orders, a widely-scrutinized metric that was seen as a key indicator of customer demand. ASML said in early 2025 it would drop the metric this year, arguing that was volatile and didn’t accurately reflect business momentum. \n\nASML in January announced plans to cut about 1,700 jobs, mainly in its technology and IT units. Fouquet said at the time the company needed to be more “agile.”",
	"summary": "",
	"secondaryBrands": [
		"technology"
	],
	"internalID": "TDH4Z5KK3NY900",
	"byline": "Sarah Jacob",
	"archived": false,
	"longURL": "https://www.bloomberg.com/news/articles/2026-04-15/asml-raises-2026-sales-forecast-as-ai-investment-fuels-growth",
	"shortURL": "https://www.bloomberg.com/news/articles/2026-04-15/asml-raises-2026-sales-forecast-as-ai-investment-fuels-growth",
	"authoredRegion": "AMER",
	"primarySite": "technology",
	"aiSummary": [
		"ASML Holding NV raised its full-year sales forecast to between €36 billion to €40 billion due to a surge in global artificial intelligence spending.",
		"The company's customers are racing to ramp up chip production to meet demand from big tech companies building out AI capacity, with US tech firms pledging more than half a trillion dollars in capital spending in 2026.",
		"ASML expects to produce at least 60 of its second-most advanced tools this year and at least 80 in 2027, but faces geopolitical headwinds in China, its largest market last year."
	],
	"brand": "technology",
	"primaryCategory": "Technology",
	"attributor": "bn",
	"published": 1776229786,
	"updatedAt": 1776237150,
	"resourceType": "Story",
	"resourceId": "TDH4Z5KK3NY900",
	"wordCount": 861,
	"premium": false,
	"readings": [],
	"type": "article",
	"card": "article",
	"abstract": [],
	"adParams": {
		"dfpTarget": {
			"contextClassification": "technology",
			"contextTopics": "infrastructure,utilities,artificial-intelligence,commodities-markets,emerging-markets,emerging-markets-economics,brics,capital-spending,c-suite",
			"contextRegion": "Europe,Asia",
			"contextCountry": "NL,CN,KR",
			"contextTickers": "ASML:NA,005930:KS,MSFT:US,GOOGL:US,1892140D:US,2330:TT,000660:KS,2426480D:FP,BARC:LN",
			"contextTagTypes": "Topic",
			"adCode": "bloomberg/technology/ai/article",
			"suid": "TDH4Z5KK3NY900",
			"currentResource": "Story|TDH4Z5KK3NY900",
			"ni": "AI,ASIA,BUSINESS,CMD,EQUITYKEY,GLOBALMACR,ITSVC,NRGKEY,RATESKEY,TEC",
			"tagr": "",
			"kwl": "BIZ_bmc2026,amazonjob,biz_AmericanAirlines,biz_Kyndryl,biz_barclays2025,biz_chanel102124,biz_chaseunitedcard25,biz_dellnvidiafeb2025,biz_generic,biz_goldman_brandsafety_2024,biz_googlenov24,biz_informatica,biz_jpmfeb2025,biz_microsoftcopilot,biz_morgan_stanley_2025,biz_morganstanley_2025,biz_morganstanley_2026,biz_morganstanley_firmwide2026,biz_morganstanley_msim2026,biz_outage,biz_panerai25,biz_richemont,biz_rolex,biz_salesforcejan25,biz_sap25,biz_saudiaramco,biz_ubsfeb2024,biz_vacheron_2021,bw_hsbcgpb2025,hermes2026,hsbcgis2026,test_2205",
			"sites": "technology",
			"isWeekend": false,
			"thematic": "technology,ai,innovative-tech,c-suite,lifestyle,markets,policy-politics,industries,business,finance,energy",
			"language": "ENGLISH",
			"url": "/2026-04-15/asml-raises-2026-sales-forecast-as-ai-investment-fuels-growth",
			"record": "tech-company-earnings"
		}
	},
	"securityIDs": [
		"ASML:NA"
	],
	"topics": [
		{
			"id": "artificial-intelligence",
			"name": "Artificial Intelligence",
			"referringId": "mobile://topics/artificial-intelligence",
			"links": {
				"self": {
					"href": "/wssmobile/v1/sites/TECHNOLOGY/topics/artificial-intelligence"
				}
			}
		}
	],
	"components": [
		{
			"role": "p",
			"parts": [
				{
					"role": "anchor",
					"parts": [
						{
							"role": "text",
							"text": "ASML Holding NV",
							"security": {
								"text": "ASML Holding NV (ASML)",
								"ticker": "ASML:NA",
								"template": "Stock",
								"name": "ASML Holding NV",
								"tickerName": "ASML:NA",
								"watchlist": true,
								"symbol": "ASML",
								"eqtIndex": false
							}
						}
					],
					"links": {
						"self": {
							"href": "/wssmobile/v1/stories/find?url=https%3A%2F%2Fwww.bloomberg.com%2Fquote%2FASML%3ANA"
						},
						"ticker": {
							"href": "/wssmobile/v1/security/ticker/full?id=asml%3ana"
						}
					}
				},
				{
					"role": "text",
					"text": " raised its full-year sales forecast as the surge in global artificial intelligence spending fuels semiconductor production and boosts demand for the company’s advanced chipmaking machines."
				}
			]
		},
		{
			"role": "p",
			"parts": [
				{
					"role": "text",
					"text": "Net sales will be between €36 billion ($42.4 billion) to €40 billion this year, the Dutch company said in a "
				},
				{
					"role": "anchor",
					"parts": [
						{
							"role": "text",
							"text": "statement"
						}
					],
					"links": {
						"self": {
							"href": "/wssmobile/v1/stories/find?url=https%3A%2F%2Fwww.bloomberg.com%2Fnews%2Fterminal%2FTDIR7Z33O5C2"
						}
					},
					"text": "statement"
				},
				{
					"role": "text",
					"text": " Wednesday. That compares to a previous range of €34 billion to €39 billion."
				}
			]
		},
		{
			"role": "p",
			"parts": [
				{
					"role": "text",
					"text": "ASML’s customers are racing to ramp up chip production this year to meet demand from big tech companies building out AI capacity. US tech firms have "
				},
				{
					"role": "anchor",
					"parts": [
						{
							"role": "text",
							"text": "pledged"
						}
					],
					"links": {
						"self": {
							"href": "/wssmobile/v1/stories/find?url=https%3A%2F%2Fwww.bloomberg.com%2Fnews%2Farticles%2F2026-02-06%2Fhow-much-is-big-tech-spending-on-ai-computing-a-staggering-650-billion-in-2026"
						}
					}
				},
				{
					"role": "text",
					"text": " more than half a trillion dollars in capital spending in 2026, and ASML is the only company that makes the advanced lithography machines that are necessary to produce the cutting-edge semiconductors they need."
				}
			]
		},
		{
			"role": "p",
			"parts": [
				{
					"role": "text",
					"text": "“We expect in fact that the supply will not meet the demand for the foreseeable future,” Chief Executive Officer "
				},
				{
					"role": "text",
					"text": "Christophe Fouquet"
				},
				{
					"role": "text",
					"text": " said in a video released with the results. “This is creating a strong constraint in the end markets from AI to mobile and PC.”"
				}
			]
		},
		{
			"role": "video",
			"imageURLs": {
				"default": "https://assets.bwbx.io/images/users/iqjWHBFdfxIU/irzDtdNQNbeY/v3/600x-1.jpg",
				"large": "https://assets.bwbx.io/images/users/iqjWHBFdfxIU/irzDtdNQNbeY/v3/-1x-1.jpg"
			},
			"links": {
				"self": {
					"href": "/wssmobile/v1/videos/453919318?idType=AVMM"
				}
			},
			"anchor": {
				"URL": "bbg://news/video/453919318"
			},
			"credit": "Source: Bloomberg",
			"caption": "WATCH: ASML raised its full-year sales forecast, with net sales expected to be between €36 billion to €40 billion this year. Charlotte Hughes-Morgan reports."
		},
		{
			"role": "p",
			"parts": [
				{
					"role": "text",
					"text": "The improved outlook was tempered by a weaker-than-expected sales forecast in the second quarter. ASML, Europe’s most valuable company, sees net sales in the second quarter of €8.4 billion to €9 billion. That compares to analyst estimates of €9.07 billion, according to data compiled by Bloomberg."
				}
			]
		},
		{
			"role": "p",
			"parts": [
				{
					"role": "text",
					"text": "ASML’s shares gained 0.4% to €1,289.40 at 9:11 a.m. in Amsterdam. The stock has risen 40% this year as some of the world’s biggest companies, including "
				},
				{
					"role": "anchor",
					"parts": [
						{
							"role": "text",
							"text": "Microsoft Corp.",
							"security": {
								"text": "Microsoft Corp. (MSFT)",
								"ticker": "MSFT:US",
								"template": "Stock",
								"name": "Microsoft Corp",
								"tickerName": "MSFT:US",
								"watchlist": true,
								"symbol": "MSFT",
								"eqtIndex": false
							}
						}
					],
					"links": {
						"self": {
							"href": "/wssmobile/v1/stories/find?url=https%3A%2F%2Fwww.bloomberg.com%2Fquote%2FMSFT%3AUS"
						},
						"ticker": {
							"href": "/wssmobile/v1/security/ticker/full?id=msft%3aus"
						}
					}
				},
				{
					"role": "text",
					"text": " and "
				},
				{
					"role": "anchor",
					"parts": [
						{
							"role": "text",
							"text": "Alphabet Inc.",
							"security": {
								"text": "Alphabet Inc. (GOOGL)",
								"ticker": "GOOGL:US",
								"template": "Stock",
								"name": "Alphabet Inc",
								"tickerName": "GOOGL:US",
								"watchlist": true,
								"symbol": "GOOGL",
								"eqtIndex": false
							}
						}
					],
					"links": {
						"self": {
							"href": "/wssmobile/v1/stories/find?url=https%3A%2F%2Fwww.bloomberg.com%2Fquote%2FGOOGL%3AUS"
						},
						"ticker": {
							"href": "/wssmobile/v1/security/ticker/full?id=googl%3aus"
						}
					}
				},
				{
					"role": "text",
					"text": ", and startups like "
				},
				{
					"role": "anchor",
					"parts": [
						{
							"role": "text",
							"text": "OpenAI",
							"security": {
								"text": "OpenAI (C)",
								"ticker": "C:US",
								"template": "Stock",
								"name": "Citigroup Inc",
								"tickerName": "C:US",
								"watchlist": true,
								"symbol": "C",
								"eqtIndex": false
							}
						}
					],
					"links": {
						"self": {
							"href": "/wssmobile/v1/stories/find?url=https%3A%2F%2Fwww.bloomberg.com%2Fquote%2FC%3AUS"
						},
						"ticker": {
							"href": "/wssmobile/v1/security/ticker/full?id=c%3aus"
						}
					}
				},
				{
					"role": "text",
					"text": " and "
				},
				{
					"role": "text",
					"text": "Anthropic PBC"
				},
				{
					"role": "text",
					"text": " plan to spend trillions of dollars on infrastructure to support AI software. "
				}
			]
		},
		{
			"role": "p",
			"parts": [
				{
					"role": "text",
					"text": "To accommodate the boom, ASML customers like chipmakers "
				},
				{
					"role": "anchor",
					"parts": [
						{
							"role": "text",
							"text": "Taiwan Semiconductor Manufacturing Co.",
							"security": {
								"text": "Taiwan Semiconductor Manufacturing Co. (TSM)",
								"ticker": "TSM:US",
								"template": "Stock",
								"name": "Taiwan Semiconductor Manufacturing Co Ltd",
								"tickerName": "TSM:US",
								"watchlist": true,
								"symbol": "TSM",
								"eqtIndex": false
							}
						}
					],
					"links": {
						"self": {
							"href": "/wssmobile/v1/stories/find?url=https%3A%2F%2Fwww.bloomberg.com%2Fquote%2FTSM%3AUS"
						},
						"ticker": {
							"href": "/wssmobile/v1/security/ticker/full?id=tsm%3aus"
						}
					}
				},
				{
					"role": "text",
					"text": " and "
				},
				{
					"role": "anchor",
					"parts": [
						{
							"role": "text",
							"text": "Samsung Electronics. Co.",
							"security": {
								"text": "Samsung Electronics. Co. (005930)",
								"ticker": "005930:KS",
								"template": "Stock",
								"name": "Samsung Electronics Co Ltd",
								"tickerName": "005930:KS",
								"watchlist": true,
								"symbol": "005930",
								"eqtIndex": false
							}
						}
					],
					"links": {
						"self": {
							"href": "/wssmobile/v1/stories/find?url=https%3A%2F%2Fwww.bloomberg.com%2Fquote%2F005930%3AKS"
						},
						"ticker": {
							"href": "/wssmobile/v1/security/ticker/full?id=005930%3aks"
						}
					}
				},
				{
					"role": "text",
					"text": " are investing in production. TSMC in January announced capital spending of as much as $56 billion for this year. South Korean chipmaker "
				},
				{
					"role": "anchor",
					"parts": [
						{
							"role": "text",
							"text": "SK Hynix Inc.",
							"security": {
								"text": "SK Hynix Inc. (000660)",
								"ticker": "000660:KS",
								"template": "Stock",
								"name": "SK hynix Inc",
								"tickerName": "000660:KS",
								"watchlist": true,
								"symbol": "000660",
								"eqtIndex": false
							}
						}
					],
					"links": {
						"self": {
							"href": "/wssmobile/v1/stories/find?url=https%3A%2F%2Fwww.bloomberg.com%2Fquote%2F000660%3AKS"
						},
						"ticker": {
							"href": "/wssmobile/v1/security/ticker/full?id=000660%3aks"
						}
					}
				},
				{
					"role": "text",
					"text": " outlined plans to "
				},
				{
					"role": "anchor",
					"parts": [
						{
							"role": "text",
							"text": "spend"
						}
					],
					"links": {
						"self": {
							"href": "/wssmobile/v1/stories/find?url=https%3A%2F%2Fwww.bloomberg.com%2Fnews%2Farticles%2F2026-03-24%2Fsk-hynix-to-buy-8-billion-of-top-end-asml-chipmaking-gear"
						}
					}
				},
				{
					"role": "text",
					"text": " about $8 billion on ASML’s cutting-edge tools in a deal that runs through 2027. "
				}
			]
		},
		{
			"role": "p",
			"parts": [
				{
					"role": "text",
					"text": "ASML expects to produce at least 60 of its second-most advanced tools, known as low NA extreme ultraviolet lithography machines, this year. “We’re increasing our move rate really quarter on quarter,” Chief Financial Officer "
				},
				{
					"role": "text",
					"text": "Roger Dassen"
				},
				{
					"role": "text",
					"text": " said in the video, adding that the company can produce at least 80 low NA EUV units in 2027. "
				}
			]
		},
		{
			"role": "p",
			"parts": [
				{
					"role": "text",
					"text": "“ASML is expanding its capacity but stopped short of committing to 90 EUV low NA for 2027,” Barclays analysts including "
				},
				{
					"role": "text",
					"text": "Simon Coles"
				},
				{
					"role": "text",
					"text": " said in a note. Investors have been preoccupied with potential semiconductor supply constraints in recent months and ASML’s ability to provide tools to keep pace with chipmakers’ demand."
				}
			]
		},
		{
			"role": "p",
			"parts": [
				{
					"role": "text",
					"text": "Read More: "
				},
				{
					"role": "anchor",
					"parts": [
						{
							"role": "text",
							"text": "US Lawmakers Propose Crackdown on Chip Tool Sales to China "
						}
					],
					"links": {
						"self": {
							"href": "/wssmobile/v1/stories/find?url=https%3A%2F%2Fwww.bloomberg.com%2Fnews%2Farticles%2F2026-04-02%2Fus-lawmakers-propose-crackdown-on-sales-of-chip-tools-to-china"
						}
					}
				}
			]
		},
		{
			"role": "p",
			"parts": [
				{
					"role": "text",
					"text": "The toolmaker also faces geopolitical headwinds in China, its largest market last year. US lawmakers this month proposed legislation that would curb sales of all of ASML’s deep ultraviolet immersion lithography, or immersion DUV, tools to China and includes banning engineers from servicing tools at certain facilities there."
				}
			]
		},
		{
			"role": "p",
			"parts": [
				{
					"role": "text",
					"text": "ASML has never been able to sell its most-advanced EUV tools to China due to US restrictions aimed at curtailing Beijing’s technology advances. The Dutch government "
				},
				{
					"role": "anchor",
					"parts": [
						{
							"role": "text",
							"text": "imposed"
						}
					],
					"links": {
						"self": {
							"href": "/wssmobile/v1/stories/find?url=https%3A%2F%2Fwww.bloomberg.com%2Fnews%2Farticles%2F2024-09-06%2Fnetherlands-aligns-export-controls-with-us-on-some-asml-machines"
						}
					}
				},
				{
					"role": "text",
					"text": " export controls on some DUV machines to the country in 2024. "
				}
			]
		},
		{
			"role": "p",
			"parts": [
				{
					"role": "text",
					"text": "“We expect that the bandwidth in our 2026 guidance accommodates potential outcomes of ongoing discussions around export controls,” Fouquet said."
				}
			]
		},
		{
			"role": "p",
			"parts": [
				{
					"role": "text",
					"text": "China accounted for 19% of net system sales in the first quarter, down from 36% in the fourth quarter. The company has previously said it expects China to contribute about 20% of its revenue."
				}
			]
		},
		{
			"role": "blockquote",
			"parts": [
				{
					"role": "text",
					"parts": [
						{
							"role": "text",
							"text": "What Bloomberg Intelligence Says"
						}
					]
				},
				{
					"role": "text",
					"parts": [
						{
							"role": "text",
							"text": "ASML can achieve its upgraded sales target of €36-€40 billion in 2026, about 4% higher at the midpoint from the previous €34-€39 billion. The company said the revised goal considered the possibility of further controls on China exports, indicating the impact is expected to be limited. Robust demand for ASML’s lithography tools can continue into 2027 due to rising AI chip demand. — "
						},
						{
							"role": "text",
							"parts": [
								{
									"role": "text",
									"text": "BI analysts "
								}
							]
						},
						{
							"role": "text",
							"parts": [
								{
									"role": "text",
									"parts": [
										{
											"role": "text",
											"text": "Masahiro Wakasugi"
										}
									]
								}
							]
						},
						{
							"role": "text",
							"parts": [
								{
									"role": "text",
									"text": " and "
								}
							]
						},
						{
							"role": "text",
							"parts": [
								{
									"role": "text",
									"parts": [
										{
											"role": "text",
											"text": "Takumi Okano"
										}
									]
								}
							]
						},
						{
							"role": "text",
							"text": " "
						}
					]
				}
			]
		},
		{
			"role": "p",
			"parts": [
				{
					"role": "text",
					"text": "The company expects its less advanced non-extreme ultraviolet lithography, or non-EUV, business to increase, in contrast to expectations from its most recent outlook."
				}
			]
		},
		{
			"role": "p",
			"parts": [
				{
					"role": "text",
					"text": "“The upside seems to be coming mainly in immersion lithography where ASML was previously expecting a decline due to a fall in China sales, but is now expecting an almost flattish trend,” Jefferies International analyst "
				},
				{
					"role": "text",
					"text": "Janardan Menon"
				},
				{
					"role": "text",
					"text": " said in a note. This could partially reflect accelerated buying in anticipation of new US curbs, he added."
				}
			]
		},
		{
			"role": "p",
			"parts": [
				{
					"role": "text",
					"text": "ASML net sales last quarter rose 13% from a year earlier to €8.77 billion, meeting analyst estimates. South Korea was ASML’s largest market in the period. Net income was up 17% to €2.76 billion. "
				}
			]
		},
		{
			"role": "p",
			"parts": [
				{
					"role": "text",
					"text": "Wednesday’s report didn’t include orders, a widely-scrutinized metric that was seen as a key indicator of customer demand. ASML "
				},
				{
					"role": "anchor",
					"parts": [
						{
							"role": "text",
							"text": "said"
						}
					],
					"links": {
						"self": {
							"href": "/wssmobile/v1/stories/find?url=https%3A%2F%2Fwww.bloomberg.com%2Fnews%2Farticles%2F2025-01-29%2Fasml-orders-beat-estimates-as-concern-over-deepseek-s-ai-grows"
						}
					}
				},
				{
					"role": "text",
					"text": " in early 2025 it would drop the metric this year, arguing that was volatile and didn’t accurately reflect business momentum. "
				}
			]
		},
		{
			"role": "p",
			"parts": [
				{
					"role": "text",
					"text": "ASML in January announced plans to "
				},
				{
					"role": "anchor",
					"parts": [
						{
							"role": "text",
							"text": "cut"
						}
					],
					"links": {
						"self": {
							"href": "/wssmobile/v1/stories/find?url=https%3A%2F%2Fwww.bloomberg.com%2Fnews%2Farticles%2F2026-01-28%2Fasml-plans-about-1-700-job-cuts-in-netherlands-us-as-sales-boom"
						}
					}
				},
				{
					"role": "text",
					"text": " about 1,700 jobs, mainly in its technology and IT units. Fouquet said at the time the company needed to be more “agile.”"
				}
			]
		},
		{
			"role": "correction",
			"parts": [
				{
					"role": "text",
					"text": "("
				},
				{
					"role": "text",
					"parts": [
						{
							"role": "text",
							"text": "Updates starting with shares in the sixth paragraph."
						}
					]
				},
				{
					"role": "text",
					"text": ")"
				}
			]
		}
	],
	"themedImages": [],
	"links": {
		"ticker": {
			"href": "/wssmobile/v1/security/ticker/compact?id=googl%3aus,msft%3aus,asml%3ana"
		}
	},
	"newsletterToutLabel": "null",
	"isMetered": true,
	"disableAds": false,
	"contentTags": [
		{
			"id": "22265117",
			"type": "Person",
			"derivedScore": 0.5114258734655335,
			"directScore": 0.5114258734655335
		},
		{
			"id": "15064806",
			"type": "Person",
			"derivedScore": 0.552219074598678,
			"directScore": 0.552219074598678
		},
		{
			"id": "20524437",
			"type": "Person",
			"derivedScore": 1.1799811142587346,
			"directScore": 1.1799811142587346
		},
		{
			"id": "beijing",
			"type": "City",
			"derivedScore": 0.378847969782814,
			"directScore": 0.378847969782814
		},
		{
			"id": "amsterdam",
			"type": "City",
			"derivedScore": 0.7125590179414542,
			"directScore": 0.7125590179414542
		},
		{
			"id": "charlotte",
			"type": "City",
			"derivedScore": 0.7865911237016053,
			"directScore": 0.7865911237016053
		},
		{
			"id": "KR",
			"type": "Country",
			"derivedScore": 2.0010398536313594,
			"directScore": 0.09499527856468366
		},
		{
			"id": "CN",
			"type": "Country",
			"derivedScore": 2.749952785646837,
			"directScore": 2.749952785646837
		},
		{
			"id": "jobs",
			"type": "Topic",
			"derivedScore": 0.019830028328611898,
			"directScore": 0.019830028328611898
		},
		{
			"id": "exports",
			"type": "Topic",
			"derivedScore": 0.24570349386213408,
			"directScore": 0.24570349386213408
		},
		{
			"id": "government",
			"type": "Topic",
			"derivedScore": 0.37110481586402266,
			"directScore": 0.37110481586402266
		},
		{
			"id": "chief-financial-officer",
			"type": "Topic",
			"derivedScore": 0.5578847969782814,
			"directScore": 0.5578847969782814
		},
		{
			"id": "investing",
			"type": "Topic",
			"derivedScore": 0.6415486307837582,
			"directScore": 0.6415486307837582
		},
		{
			"id": "software",
			"type": "Topic",
			"derivedScore": 0.6674220963172804,
			"directScore": 0.6674220963172804
		},
		{
			"id": "infrastructure",
			"type": "Topic",
			"derivedScore": 16.858386228903832,
			"directScore": 0.6728989612842304
		},
		{
			"id": "startups",
			"type": "Topic",
			"derivedScore": 0.6874409820585458,
			"directScore": 0.6874409820585458
		},
		{
			"id": "chief-executive-officer",
			"type": "Topic",
			"derivedScore": 0.8411709159584514,
			"directScore": 0.8411709159584514
		},
		{
			"id": "capital-spending",
			"type": "Topic",
			"derivedScore": 1.521813031161473,
			"directScore": 1.521813031161473
		},
		{
			"id": "artificial-intelligence",
			"type": "Topic",
			"derivedScore": 9.244690650973375,
			"directScore": 9.244690650973375
		},
		{
			"id": "BARC:LN",
			"type": "Company",
			"derivedScore": 0.5167138810198301,
			"directScore": 0.5167138810198301
		},
		{
			"id": "2426480D:FP",
			"type": "Company",
			"derivedScore": 0.5533522190745986,
			"directScore": 0.5533522190745986
		},
		{
			"id": "000660:KS",
			"type": "Company",
			"derivedScore": 0.6168083097261567,
			"directScore": 0.6168083097261567
		},
		{
			"id": "2330:TT",
			"type": "Company",
			"derivedScore": 0.6551463644948065,
			"directScore": 0.6551463644948065
		},
		{
			"id": "1892140D:US",
			"type": "Company",
			"derivedScore": 0.6827195467422096,
			"directScore": 0.6827195467422096
		},
		{
			"id": "GOOGL:US",
			"type": "Company",
			"derivedScore": 0.6908404154863078,
			"directScore": 0.6908404154863078
		},
		{
			"id": "MSFT:US",
			"type": "Company",
			"derivedScore": 0.6946175637393768,
			"directScore": 0.6946175637393768
		},
		{
			"id": "005930:KS",
			"type": "Company",
			"derivedScore": 1.9355996222851748,
			"directScore": 1.9355996222851748
		},
		{
			"id": "ASML:NA",
			"type": "Company",
			"derivedScore": 16.745986779981116,
			"directScore": 16.745986779981116
		},
		{
			"id": "Europe",
			"type": "Region",
			"derivedScore": 16.77924942579033,
			"directScore": 0.7580736543909349
		},
		{
			"id": "finance",
			"type": "Classification",
			"derivedScore": 0.5167138810198301,
			"directScore": 0
		},
		{
			"id": "NL",
			"type": "Country",
			"derivedScore": 16.745986779981116,
			"directScore": 0
		},
		{
			"id": "c-suite",
			"type": "Topic",
			"derivedScore": 1.0261722282927401,
			"directScore": 0
		},
		{
			"id": "utilities",
			"type": "Topic",
			"derivedScore": 16.84838349847264,
			"directScore": 0
		},
		{
			"id": "future-of-work",
			"type": "Topic",
			"derivedScore": 0.019830028328611898,
			"directScore": 0
		},
		{
			"id": "megacity",
			"type": "Topic",
			"derivedScore": 0.378847969782814,
			"directScore": 0
		},
		{
			"id": "US",
			"type": "Country",
			"derivedScore": 1.3736483960727108,
			"directScore": 0
		},
		{
			"id": "global-trade",
			"type": "Topic",
			"derivedScore": 0.24570349386213408,
			"directScore": 0
		},
		{
			"id": "TW",
			"type": "Country",
			"derivedScore": 0.6551463644948065,
			"directScore": 0
		},
		{
			"id": "UK",
			"type": "Country",
			"derivedScore": 0.5167138810198301,
			"directScore": 0
		},
		{
			"id": "GB",
			"type": "Country",
			"derivedScore": 0.5167138810198301,
			"directScore": 0
		},
		{
			"id": "retail",
			"type": "Topic",
			"derivedScore": 0.5533522190745986,
			"directScore": 0
		},
		{
			"id": "FR",
			"type": "Country",
			"derivedScore": 0.5533522190745986,
			"directScore": 0
		},
		{
			"id": "emerging-markets",
			"type": "Topic",
			"derivedScore": 3.2457264655045344,
			"directScore": 0
		},
		{
			"id": "Asia",
			"type": "Region",
			"derivedScore": 3.2457264655045344,
			"directScore": 0
		},
		{
			"id": "commodities-markets",
			"type": "Topic",
			"derivedScore": 4.674794974988966,
			"directScore": 0
		},
		{
			"id": "US",
			"type": "Region",
			"derivedScore": 1.3736483960727108,
			"directScore": 0
		},
		{
			"id": "brics",
			"type": "Topic",
			"derivedScore": 2.749952785646837,
			"directScore": 0
		},
		{
			"id": "software-company",
			"type": "Topic",
			"derivedScore": 0.6946175637393768,
			"directScore": 0
		},
		{
			"id": "consumer-discretionary",
			"type": "Topic",
			"derivedScore": 0.5533522190745986,
			"directScore": 0
		},
		{
			"id": "emerging-markets-economics",
			"type": "Topic",
			"derivedScore": 3.2077824584654095,
			"directScore": 0
		},
		{
			"id": "technology",
			"type": "Classification",
			"derivedScore": 17.698861961378068,
			"directScore": 0
		},
		{
			"id": "future-innovation",
			"type": "Topic",
			"derivedScore": 0.019830028328611898,
			"directScore": 0
		}
	],
	"followAuthorDetails": {
		"enabled": true,
		"authorId": "18599952",
		"authorName": "Sarah Jacob"
	},
	"collections": {
		"record": {
			"title": "Tech Earnings",
			"slug": "tech-company-earnings",
			"navLinks": [
				{
					"title": "Micron",
					"story": {
						"id": "2026-03-18/micron-gives-upbeat-forecast-after-demand-soars-for-memory-chips",
						"type": "article",
						"internalID": "TC25CKKGZAJH00",
						"title": "Micron’s Capital Spending Growth Overshadows Booming Sales",
						"summary": "",
						"autoGeneratedSummary": "Micron Technology Inc. warned that it will need to spend heavily on production to meet burgeoning demand, overshadowing a generally upbeat forecast from the largest US maker of computer memory chips.",
						"abstract": [],
						"published": 1773864300,
						"updatedAt": 1773932177,
						"wordCount": 617,
						"premium": false,
						"label": "AI",
						"secondaryBrands": [
							"technology"
						],
						"byline": "Dina Bass",
						"shortURL": "https://www.bloomberg.com/news/articles/2026-03-18/micron-gives-upbeat-forecast-after-demand-soars-for-memory-chips",
						"longURL": "https://www.bloomberg.com/news/articles/2026-03-18/micron-gives-upbeat-forecast-after-demand-soars-for-memory-chips",
						"primaryCategory": "Technology",
						"primarySite": "technology",
						"eyebrowSite": "technology",
						"readings": [
							{
								"url": "https://assets.bwbx.io/s3/readings/TC5ICQKK3NYB1773932178272.mp3",
								"voice": "Matthew",
								"durationMs": 222792
							}
						],
						"collections": {
							"newsletterEntitlements": [
								"TECH_NEWSLETTER"
							]
						},
						"authorHeadshot": "https://assets.bwbx.io/images/users/iqjWHBFdfxIU/idfahcnrlSQw/v3/80x80.webp",
						"links": {
							"self": {
								"href": "/wssmobile/v1/stories/TC25CKKGZAJH00?updatedAt=2026-03-19T14:56:17.914Z"
							}
						},
						"image": "https://assets.bwbx.io/images/users/iqjWHBFdfxIU/iGhmHpLRuBWE/v0/600x-1.webp",
						"thumbnailImage": "https://assets.bwbx.io/images/users/iqjWHBFdfxIU/iGhmHpLRuBWE/v0/360x-1.webp",
						"aspectRatio": 1.4035088,
						"card": "article",
						"contentTags": [
							{
								"id": "chief-financial-officer",
								"type": "Topic"
							},
							{
								"id": "earnings",
								"type": "Topic"
							},
							{
								"id": "smartphone",
								"type": "Topic"
							},
							{
								"id": "automotive",
								"type": "Topic"
							},
							{
								"id": "chief-executive-officer",
								"type": "Topic"
							},
							{
								"id": "artificial-intelligence",
								"type": "Topic"
							},
							{
								"id": "capital-spending",
								"type": "Topic"
							},
							{
								"id": "16136048",
								"type": "Person"
							},
							{
								"id": "1729604",
								"type": "Person"
							},
							{
								"id": "1977912",
								"type": "Person"
							},
							{
								"id": "philadelphia",
								"type": "City"
							},
							{
								"id": "HPQ:US",
								"type": "Company"
							},
							{
								"id": "000660:KS",
								"type": "Company"
							},
							{
								"id": "005930:KS",
								"type": "Company"
							},
							{
								"id": "NVDA:US",
								"type": "Company"
							},
							{
								"id": "2586901D:US",
								"type": "Company"
							},
							{
								"id": "MU:US",
								"type": "Company"
							},
							{
								"id": "new-york",
								"type": "Location"
							},
							{
								"id": "markets",
								"type": "Classification"
							},
							{
								"id": "c-suite",
								"type": "Topic"
							},
							{
								"id": "utilities",
								"type": "Topic"
							},
							{
								"id": "emerging-markets",
								"type": "Topic"
							},
							{
								"id": "Asia",
								"type": "Region"
							},
							{
								"id": "infrastructure",
								"type": "Topic"
							},
							{
								"id": "US",
								"type": "Region"
							},
							{
								"id": "mobile-phones",
								"type": "Topic"
							},
							{
								"id": "KR",
								"type": "Country"
							},
							{
								"id": "lifestyle",
								"type": "Topic"
							},
							{
								"id": "emerging-markets-economics",
								"type": "Topic"
							},
							{
								"id": "US",
								"type": "Country"
							},
							{
								"id": "transportation",
								"type": "Topic"
							},
							{
								"id": "technology",
								"type": "Classification"
							}
						],
						"isMetered": true,
						"meta": {
							"newsletterToutLabel": null,
							"newsletterSlug": null,
							"terminalBlogId": null
						}
					}
				},
				{
					"title": "Adobe",
					"story": {
						"id": "2026-03-12/adobe-announces-ceo-to-step-down-gives-lackluster-forecast",
						"type": "article",
						"internalID": "TBSNXMKK3NY900",
						"title": "Adobe CEO to Step Down in Face of Investor Concerns Over AI",
						"summary": "",
						"autoGeneratedSummary": "Adobe Inc. Chief Executive Officer Shantanu Narayen will resign from his position atop the creative software giant amid deep skepticism about the company’s ability to thrive in the AI era.",
						"abstract": [],
						"published": 1773346766,
						"updatedAt": 1773410942,
						"wordCount": 690,
						"premium": false,
						"label": "AI",
						"secondaryBrands": [
							"technology"
						],
						"byline": "Brody Ford",
						"shortURL": "https://www.bloomberg.com/news/articles/2026-03-12/adobe-announces-ceo-to-step-down-gives-lackluster-forecast",
						"longURL": "https://www.bloomberg.com/news/articles/2026-03-12/adobe-announces-ceo-to-step-down-gives-lackluster-forecast",
						"primaryCategory": "Technology",
						"primarySite": "technology",
						"eyebrowSite": "technology",
						"readings": [
							{
								"url": "https://assets.bwbx.io/s3/readings/TBUBI2KJH6V41773618295444.mp3",
								"voice": "Matthew",
								"durationMs": 250896
							}
						],
						"collections": {
							"newsletterEntitlements": [
								"TECH_NEWSLETTER"
							]
						},
						"authorHeadshot": "https://assets.bwbx.io/images/users/iqjWHBFdfxIU/iLqiZPwPmDUs/v2/80x80.webp",
						"links": {
							"self": {
								"href": "/wssmobile/v1/stories/TBSNXMKK3NY900?updatedAt=2026-03-13T14:09:02.453Z"
							}
						},
						"image": "https://assets.bwbx.io/images/users/iqjWHBFdfxIU/iUgXNyP83dr4/v0/600x-1.webp",
						"thumbnailImage": "https://assets.bwbx.io/images/users/iqjWHBFdfxIU/iUgXNyP83dr4/v0/360x-1.webp",
						"aspectRatio": 1.5003752,
						"card": "article",
						"contentTags": [
							{
								"id": "3279606",
								"type": "Person"
							},
							{
								"id": "21395829",
								"type": "Person"
							},
							{
								"id": "3224315",
								"type": "Person"
							},
							{
								"id": "3332391",
								"type": "Person"
							},
							{
								"id": "new-york",
								"type": "Location"
							},
							{
								"id": "earnings",
								"type": "Topic"
							},
							{
								"id": "media",
								"type": "Topic"
							},
							{
								"id": "social-network",
								"type": "Topic"
							},
							{
								"id": "c-suite",
								"type": "Topic"
							},
							{
								"id": "software",
								"type": "Topic"
							},
							{
								"id": "artificial-intelligence",
								"type": "Topic"
							},
							{
								"id": "chief-executive-officer",
								"type": "Topic"
							},
							{
								"id": "GOOGL:US",
								"type": "Company"
							},
							{
								"id": "FIG:US",
								"type": "Company"
							},
							{
								"id": "MSFT:US",
								"type": "Company"
							},
							{
								"id": "TEAM:US",
								"type": "Company"
							},
							{
								"id": "CRM:US",
								"type": "Company"
							},
							{
								"id": "ADBE:US",
								"type": "Company"
							},
							{
								"id": "US",
								"type": "Region"
							},
							{
								"id": "software-company",
								"type": "Topic"
							},
							{
								"id": "US",
								"type": "Country"
							},
							{
								"id": "media-and-entertainment",
								"type": "Topic"
							},
							{
								"id": "technology",
								"type": "Classification"
							}
						],
						"isMetered": true,
						"meta": {
							"newsletterToutLabel": null,
							"newsletterSlug": null,
							"terminalBlogId": null
						}
					}
				},
				{
					"title": "Oracle",
					"story": {
						"id": "2026-03-10/oracle-posts-strong-cloud-revenue-growth-following-ai-bookings",
						"type": "article",
						"internalID": "TBN4YVKK3NYA00",
						"title": "Oracle Soars on Strong AI Cloud Sales, Fiscal-Year Outlook",
						"summary": "",
						"autoGeneratedSummary": "Oracle Corp. shares soared as much as 15% on Wednesday after the software and cloud services company reported strong sales and issued an outlook that suggests little letup in demand for AI computing.",
						"abstract": [],
						"published": 1773173730,
						"updatedAt": 1773238325,
						"wordCount": 716,
						"premium": false,
						"label": "Cloud",
						"secondaryBrands": [
							"technology"
						],
						"byline": "Brody Ford",
						"shortURL": "https://www.bloomberg.com/news/articles/2026-03-10/oracle-posts-strong-cloud-revenue-growth-following-ai-bookings",
						"longURL": "https://www.bloomberg.com/news/articles/2026-03-10/oracle-posts-strong-cloud-revenue-growth-following-ai-bookings",
						"primaryCategory": "Technology",
						"primarySite": "technology",
						"eyebrowSite": "technology",
						"readings": [
							{
								"url": "https://assets.bwbx.io/s3/readings/TBQMK5KJH6V61773287554743.mp3",
								"voice": "Matthew",
								"durationMs": 241848
							}
						],
						"collections": {
							"newsletterEntitlements": [
								"TECH_NEWSLETTER"
							]
						},
						"authorHeadshot": "https://assets.bwbx.io/images/users/iqjWHBFdfxIU/iLqiZPwPmDUs/v2/80x80.webp",
						"links": {
							"self": {
								"href": "/wssmobile/v1/stories/TBN4YVKK3NYA00?updatedAt=2026-03-11T14:12:05.239Z"
							}
						},
						"image": "https://assets.bwbx.io/images/users/iqjWHBFdfxIU/iQEbOokqk7m0/v0/600x-1.webp",
						"thumbnailImage": "https://assets.bwbx.io/images/users/iqjWHBFdfxIU/iQEbOokqk7m0/v0/360x-1.webp",
						"aspectRatio": 1.5026296,
						"card": "article",
						"contentTags": [
							{
								"id": "wall-street",
								"type": "Topic"
							},
							{
								"id": "capital-markets",
								"type": "Topic"
							},
							{
								"id": "earnings",
								"type": "Topic"
							},
							{
								"id": "capital-expenditures",
								"type": "Topic"
							},
							{
								"id": "cash-flow",
								"type": "Topic"
							},
							{
								"id": "infrastructure",
								"type": "Topic"
							},
							{
								"id": "software",
								"type": "Topic"
							},
							{
								"id": "cloud-computing",
								"type": "Topic"
							},
							{
								"id": "artificial-intelligence",
								"type": "Topic"
							},
							{
								"id": "RY:CN",
								"type": "Company"
							},
							{
								"id": "META:US",
								"type": "Company"
							},
							{
								"id": "ORCL:US",
								"type": "Company"
							},
							{
								"id": "20428467",
								"type": "Person"
							},
							{
								"id": "1491757",
								"type": "Person"
							},
							{
								"id": "20862416",
								"type": "Person"
							},
							{
								"id": "new-york",
								"type": "Location"
							},
							{
								"id": "markets",
								"type": "Classification"
							},
							{
								"id": "finance",
								"type": "Classification"
							},
							{
								"id": "US",
								"type": "Region"
							},
							{
								"id": "CA",
								"type": "Country"
							},
							{
								"id": "software-company",
								"type": "Topic"
							},
							{
								"id": "US",
								"type": "Country"
							},
							{
								"id": "technology",
								"type": "Classification"
							}
						],
						"isMetered": true,
						"meta": {
							"newsletterToutLabel": null,
							"newsletterSlug": null,
							"terminalBlogId": null
						}
					}
				},
				{
					"title": "TSMC",
					"story": {
						"id": "2026-03-10/tsmc-sales-grow-30-on-sustained-global-demand-for-ai-hardware",
						"type": "article",
						"internalID": "TBMCIEKJH6V500",
						"title": "TSMC Sales Jump 30% Though Memory Chip Crunch Saps Mobile Demand",
						"summary": "",
						"autoGeneratedSummary": "Taiwan Semiconductor Manufacturing Co.’s sales growth is running behind lofty expectations in 2026, suggesting sky-rocketing memory prices may be hurting even high-end smartphone and PC demand.",
						"abstract": [],
						"published": 1773121388,
						"updatedAt": 1773138964,
						"wordCount": 413,
						"premium": false,
						"label": "Asia",
						"secondaryBrands": [
							"technology"
						],
						"byline": "Debby Wu and Gao Yuan",
						"shortURL": "https://www.bloomberg.com/news/articles/2026-03-10/tsmc-sales-grow-30-on-sustained-global-demand-for-ai-hardware",
						"longURL": "https://www.bloomberg.com/news/articles/2026-03-10/tsmc-sales-grow-30-on-sustained-global-demand-for-ai-hardware",
						"primaryCategory": "Technology",
						"primarySite": "technology",
						"eyebrowSite": "technology",
						"readings": [
							{
								"url": "https://assets.bwbx.io/s3/readings/TBOAYZKJH6V41773185086239.mp3",
								"voice": "Matthew",
								"durationMs": 160368
							}
						],
						"collections": {
							"newsletterEntitlements": [
								"TECH_NEWSLETTER"
							]
						},
						"links": {
							"self": {
								"href": "/wssmobile/v1/stories/TBMCIEKJH6V500?updatedAt=2026-03-10T10:36:04.446Z"
							}
						},
						"image": "https://assets.bwbx.io/images/users/iqjWHBFdfxIU/iZ3g1Xofm9_M/v0/600x-1.webp",
						"thumbnailImage": "https://assets.bwbx.io/images/users/iqjWHBFdfxIU/iZ3g1Xofm9_M/v0/360x-1.webp",
						"aspectRatio": 1.4992504,
						"card": "article",
						"contentTags": [
							{
								"id": "0390704D:HK",
								"type": "Company"
							},
							{
								"id": "ORCL:US",
								"type": "Company"
							},
							{
								"id": "MSFT:US",
								"type": "Company"
							},
							{
								"id": "META:US",
								"type": "Company"
							},
							{
								"id": "AMZN:US",
								"type": "Company"
							},
							{
								"id": "GOOGL:US",
								"type": "Company"
							},
							{
								"id": "AMD:US",
								"type": "Company"
							},
							{
								"id": "AAPL:US",
								"type": "Company"
							},
							{
								"id": "NVDA:US",
								"type": "Company"
							},
							{
								"id": "2330:TT",
								"type": "Company"
							},
							{
								"id": "USD:CUR",
								"type": "Currency"
							},
							{
								"id": "TW",
								"type": "Country"
							},
							{
								"id": "engineering",
								"type": "Topic"
							},
							{
								"id": "debt",
								"type": "Topic"
							},
							{
								"id": "automotive",
								"type": "Topic"
							},
							{
								"id": "gadgets",
								"type": "Topic"
							},
							{
								"id": "infrastructure",
								"type": "Topic"
							},
							{
								"id": "smartphone",
								"type": "Topic"
							},
							{
								"id": "artificial-intelligence",
								"type": "Topic"
							},
							{
								"id": "texas",
								"type": "Location"
							},
							{
								"id": "finance",
								"type": "Classification"
							},
							{
								"id": "utilities",
								"type": "Topic"
							},
							{
								"id": "bonds",
								"type": "Topic"
							},
							{
								"id": "currency",
								"type": "Topic"
							},
							{
								"id": "lifestyle",
								"type": "Topic"
							},
							{
								"id": "US",
								"type": "Country"
							},
							{
								"id": "markets",
								"type": "Classification"
							},
							{
								"id": "emerging-markets",
								"type": "Topic"
							},
							{
								"id": "Asia",
								"type": "Region"
							},
							{
								"id": "HK",
								"type": "Country"
							},
							{
								"id": "US",
								"type": "Region"
							},
							{
								"id": "mobile-phones",
								"type": "Topic"
							},
							{
								"id": "fixed-income",
								"type": "Topic"
							},
							{
								"id": "software-company",
								"type": "Topic"
							},
							{
								"id": "consumer-discretionary",
								"type": "Topic"
							},
							{
								"id": "emerging-markets-economics",
								"type": "Topic"
							},
							{
								"id": "transportation",
								"type": "Topic"
							},
							{
								"id": "technology",
								"type": "Classification"
							}
						],
						"isMetered": true,
						"meta": {
							"newsletterToutLabel": null,
							"newsletterSlug": null,
							"terminalBlogId": null
						}
					}
				},
				{
					"title": "CATL",
					"story": {
						"id": "2026-03-09/catl-defies-ev-price-war-as-energy-storage-boom-bolsters-profit",
						"type": "article",
						"internalID": "TBKW5ET9NJLS00",
						"title": "CATL Shares Rally on Profit Beat Fueled by Energy Storage Boom",
						"summary": "",
						"autoGeneratedSummary": "Contemporary Amperex Technology Co. Ltd. shares jumped the most in about six months on Tuesday after the world’s largest maker of electric-vehicle batteries’ earnings beat analyst estimates.",
						"abstract": [],
						"published": 1773058492,
						"updatedAt": 1773107238,
						"wordCount": 497,
						"premium": false,
						"franchise": "hyperdrive",
						"secondaryBrands": [
							"markets",
							"business"
						],
						"byline": "Bloomberg News",
						"shortURL": "https://www.bloomberg.com/news/articles/2026-03-09/catl-defies-ev-price-war-as-energy-storage-boom-bolsters-profit",
						"longURL": "https://www.bloomberg.com/news/articles/2026-03-09/catl-defies-ev-price-war-as-energy-storage-boom-bolsters-profit",
						"primaryCategory": "Markets",
						"primarySite": "markets",
						"eyebrowSite": "markets",
						"readings": [
							{
								"url": "https://assets.bwbx.io/s3/readings/TBNU1MT9NJLT1773198379265.mp3",
								"voice": "Matthew",
								"durationMs": 179424
							}
						],
						"links": {
							"self": {
								"href": "/wssmobile/v1/stories/TBKW5ET9NJLS00?updatedAt=2026-03-10T01:47:18.727Z"
							}
						},
						"card": "article",
						"contentTags": [
							{
								"id": "HU",
								"type": "Country"
							},
							{
								"id": "CN",
								"type": "Country"
							},
							{
								"id": "24667176",
								"type": "Person"
							},
							{
								"id": "Europe",
								"type": "Region"
							},
							{
								"id": "CNY:CUR",
								"type": "Currency"
							},
							{
								"id": "debt",
								"type": "Topic"
							},
							{
								"id": "bonds",
								"type": "Topic"
							},
							{
								"id": "banking",
								"type": "Topic"
							},
							{
								"id": "regulation",
								"type": "Topic"
							},
							{
								"id": "labor",
								"type": "Topic"
							},
							{
								"id": "artificial-intelligence",
								"type": "Topic"
							},
							{
								"id": "earnings",
								"type": "Topic"
							},
							{
								"id": "renewable-energy",
								"type": "Topic"
							},
							{
								"id": "energy-storage",
								"type": "Topic"
							},
							{
								"id": "200625:CH",
								"type": "Company"
							},
							{
								"id": "1211:HK",
								"type": "Company"
							},
							{
								"id": "300750:CH",
								"type": "Company"
							},
							{
								"id": "markets",
								"type": "Classification"
							},
							{
								"id": "finance",
								"type": "Classification"
							},
							{
								"id": "greener-living",
								"type": "Topic"
							},
							{
								"id": "government",
								"type": "Topic"
							},
							{
								"id": "industrials",
								"type": "Topic"
							},
							{
								"id": "esg-concerns",
								"type": "Topic"
							},
							{
								"id": "emerging-markets",
								"type": "Topic"
							},
							{
								"id": "Asia",
								"type": "Region"
							},
							{
								"id": "infrastructure",
								"type": "Topic"
							},
							{
								"id": "commodities-markets",
								"type": "Topic"
							},
							{
								"id": "HK",
								"type": "Country"
							},
							{
								"id": "brics",
								"type": "Topic"
							},
							{
								"id": "energy-industry",
								"type": "Topic"
							},
							{
								"id": "fixed-income",
								"type": "Topic"
							},
							{
								"id": "automotive",
								"type": "Topic"
							},
							{
								"id": "climate-change",
								"type": "Topic"
							},
							{
								"id": "esg",
								"type": "Topic"
							},
							{
								"id": "consumer-discretionary",
								"type": "Topic"
							},
							{
								"id": "currency",
								"type": "Topic"
							},
							{
								"id": "lifestyle",
								"type": "Topic"
							},
							{
								"id": "emerging-markets-economics",
								"type": "Topic"
							},
							{
								"id": "transportation",
								"type": "Topic"
							},
							{
								"id": "technology",
								"type": "Classification"
							}
						],
						"isMetered": true,
						"meta": {
							"newsletterToutLabel": null,
							"newsletterSlug": null,
							"terminalBlogId": null
						}
					}
				},
				{
					"title": "HPE",
					"story": {
						"id": "2026-03-09/hpe-projects-sales-that-top-estimates-on-ai-hardware-demand",
						"type": "article",
						"internalID": "TBN8N6KK3NY800",
						"title": "HPE Projects Sales That Top Estimates on AI Hardware Demand",
						"summary": "",
						"autoGeneratedSummary": "Hewlett Packard Enterprise Co. gave an outlook for revenue in the current quarter that exceeded analysts’ estimates, a sign the company is benefiting from solid demand for hardware that helps customers run AI workloads.",
						"abstract": [],
						"published": 1773087088,
						"updatedAt": 1773087088,
						"wordCount": 467,
						"premium": false,
						"secondaryBrands": [
							"technology"
						],
						"byline": "Dina Bass",
						"shortURL": "https://www.bloomberg.com/news/articles/2026-03-09/hpe-projects-sales-that-top-estimates-on-ai-hardware-demand",
						"longURL": "https://www.bloomberg.com/news/articles/2026-03-09/hpe-projects-sales-that-top-estimates-on-ai-hardware-demand",
						"primaryCategory": "Technology",
						"primarySite": "technology",
						"eyebrowSite": "technology",
						"readings": [
							{
								"url": "https://assets.bwbx.io/s3/readings/TBN8N6KK3NY81773142862829.mp3",
								"voice": "Matthew",
								"durationMs": 173016
							}
						],
						"authorHeadshot": "https://assets.bwbx.io/images/users/iqjWHBFdfxIU/idfahcnrlSQw/v3/80x80.webp",
						"links": {
							"self": {
								"href": "/wssmobile/v1/stories/TBN8N6KK3NY800?updatedAt=2026-03-09T20:11:28.332Z"
							}
						},
						"image": "https://assets.bwbx.io/images/users/iqjWHBFdfxIU/iWhRj7RpnbgE/v1/600x-1.webp",
						"thumbnailImage": "https://assets.bwbx.io/images/users/iqjWHBFdfxIU/iWhRj7RpnbgE/v1/360x-1.webp",
						"aspectRatio": 1.5003752,
						"card": "article",
						"contentTags": [
							{
								"id": "17934535",
								"type": "Person"
							},
							{
								"id": "new-york",
								"type": "Location"
							},
							{
								"id": "chief-executive-officer",
								"type": "Topic"
							},
							{
								"id": "environment",
								"type": "Topic"
							},
							{
								"id": "earnings",
								"type": "Topic"
							},
							{
								"id": "hardware",
								"type": "Topic"
							},
							{
								"id": "artificial-intelligence",
								"type": "Topic"
							},
							{
								"id": "0947689D:IJ",
								"type": "Company"
							},
							{
								"id": "HPE:US",
								"type": "Company"
							},
							{
								"id": "greener-living",
								"type": "Topic"
							},
							{
								"id": "c-suite",
								"type": "Topic"
							},
							{
								"id": "utilities",
								"type": "Topic"
							},
							{
								"id": "emerging-markets",
								"type": "Topic"
							},
							{
								"id": "Asia",
								"type": "Region"
							},
							{
								"id": "ID",
								"type": "Country"
							},
							{
								"id": "infrastructure",
								"type": "Topic"
							},
							{
								"id": "telecommunication-services",
								"type": "Topic"
							},
							{
								"id": "US",
								"type": "Region"
							},
							{
								"id": "emerging-markets-economics",
								"type": "Topic"
							},
							{
								"id": "US",
								"type": "Country"
							},
							{
								"id": "technology",
								"type": "Classification"
							}
						],
						"isMetered": true,
						"meta": {
							"newsletterToutLabel": null,
							"newsletterSlug": null,
							"terminalBlogId": null
						}
					}
				}
			]
		},
		"recordId": "tech-company-earnings",
		"weekend": {}
	},
	"scrapedAt": "2026-04-15T10:29:33.459Z",
	"sourceUrl": "https://www.bloomberg.com/news/articles/2026-04-15/asml-raises-2026-sales-forecast-as-ai-investment-fuels-growth?srnd=homepage-europe"
}
```