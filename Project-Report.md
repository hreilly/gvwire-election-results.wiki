## Background

GV Wire is a small independent news organization based out of California's Central Valley, where 2018 promised to host some incredibly contentious elections. With a limited staff and a lot of territory to cover on election night, freeing up GV Wire's reporters was a major priority for their team. Additionally, most local news sources in this area input vote results by hand, meaning automated, up-to-the-minute numbers would provide a competitive edge. The news team wanted to report on statewide and Fresno County results, which seemed to indicate I would only have to find a way to collect, store, and display data from two sources.

This project request arrived on my desk amidst 80 hour weeks of development for the Granville Homes consumer-facing and sales-facing websites. Consequently, it didn't get started until less than 3 weeks before the election. Discovery was necessarily fast and intense, but expedited by the fact that the California Secretary of State offers an elections API served in a variety of formats, including some beautifully organized JSON. The Fresno County election results website was basically the opposite, meaning it was going to take a lot of moving pieces to get the data in a form I could actually use. Because of the unique requirements, I thought this project would be a perfect opportunity to explore Python for data parsing. I'd initially hoped to deploy the final product using PHP (I have a deep love for the stability of server-side scripting), but I ran up against the clock and had to commit to a full Javascript implementation. To complicate the situation, our indispensable software engineer/sysadmin was headed out of the country for two weeks, so I requested an install of Anaconda on the server and tried not to think about the fact that my safety net was going to be thousands of miles away.

Since that first fateful install, I've come to understand Linux environments enough that I configured and deployed GV Wire's new EC2 instance in March of 2020. It's interesting to look back on how this project has evolved as I've become more familiar with server administration, especially regarding troubleshooting and access.

## Data

After connecting to the Secretary of State API, incorporating that data only required the thorough identification of the JSON structure and writing the proper key/value calls. I tackled this portion first to establish a proof of concept and give myself time to puzzle out how I wanted to rebuild the Fresno County data. After some research, I decided on using BeautifulSoup to scrape the HTML and Pandas to reinterpret that data to a format I could use. By far, the most difficult part of this project was parsing and reorganizing the reported data from the Fresno County Registrar of Voters. This site, though effective in displaying results on the surface, utilizes tables with utter brute force and pretty much disregards the organizational abilities of table structure. On the entire page, there was one ID. Thankfully, it was on the enclosing div that contained all the tables, meaning I could easily limit my soup. The underlying structure is easier to show, so I'll include an example of the code for a single race: 

```
<table width="100%" border="">
    <tbody>
        <tr>
            <td align="center">
            <table width="80%" cellpadding="0" cellspacing="0">
                <tbody>
                    <tr>
                        <th align="left">GOVERNOR</th>
                        <td align="right"></td>
                        <td align="right"></td>
                    </tr>
                    <tr>
                        <td align="left"></td>
                        <td></td>
                        <td align="right">Total</td>
                    </tr>
                    <tr>
                        <td align="left">Number of Precincts</td>
                        <td></td>
                        <td align="right">640</td>
                        <td align="right"></td>
                    </tr>
                    <tr>
                        <td align="left">Precincts Reporting</td>
                        <td></td>
                        <td align="right">640</td>
                        <td align="right">100.0  %</td>
                    </tr>
                    <tr>
                        <td align="left">Vote For</td>
                        <td></td>
                        <td align="right">1</td>
                        <td align="right"></td>
                    </tr>
                    <tr>
                        <td align="left">Times Counted</td>
                        <td></td>
                        <td align="right">177550/455662</td>
                        <td align="right">39.0  %</td>
                    </tr>
                    <tr>
                        <td align="left">Total Votes</td>
                        <td></td>
                        <td align="right">175287</td>
                        <td align="right"></td>
                    </tr>
                    <tr>
                        <td align="left">Times Blank Voted</td>
                        <td></td>
                        <td align="right">2248</td>
                        <td align="right"></td>
                    </tr>
                    <tr>
                        <td align="left">Times Over Voted</td>
                        <td></td>
                        <td align="right">15</td>
                        <td align="right"></td>
                    </tr>
                    <tr>
                        <td align="left">Number Of Under Votes</td>
                        <td></td>
                        <td align="right">0</td>
                        <td align="right"></td>
                    </tr>
                    <tr>
                        <td colspan="4"><hr>
                        </td>
                    </tr>
                    <tr>
                        <td align="left">JOHN H. COX</td>
                        <td align="left">REP</td>
                        <td align="right">93931</td>
                        <td align="right">53.59%</td>
                    </tr>
                    <tr>
                        <td align="left">GAVIN NEWSOM</td>
                        <td align="left">DEM</td>
                        <td align="right">81356</td>
                        <td align="right">46.41%</td>
                    </tr>
                </tbody>
            </table>
            </td>
        </tr>
    </tbody>
</table>
```

To further complicate things, there was no zero-data page available for Fresno County until the Friday before the results went live, so the concept had to be built around the June 5th primary results page. Ultimately, I ended up needing only about 20 of the 200+ data frames produced by outputting the filtered soup to Pandas - there's a printout in my file drawer with all the arrays numbered so I could identify what I actually needed. To view how I ultimately cleaned up and rebuilt the data from this page, take a look at the fcrov_data.py file, which is (hopefully) thoroughly commented. I went through a few iterations of output types, initially concatenating all the data frames to a single JSON file, then looking at CSV, and ultimately landing on individual JSON files for each data frame, a solution that worked well with my Javascript methodology. Since it only needed to run every 10 minutes, it worked for this implementation and laid a foundation for me to build up future iterations of the concept.

## Design

GV Wire is a bit of a traffic oddity with a near 50/50 split between mobile and desktop, meaning both layouts had to be given equal priority. The backend of their site is rather bulky and already contributes to a slow DOM response, so my work needed to be as lightweight and snappy as possible. Additionally, because of the time crunch and the number of users still relying on older browsers, I opted to build a single flex layout - my preference is to always include a grid version, but there wasn't time to build a separate layout with @supports. The addition of live filtering eliminated the need for other interactive sorting elements and, subsequently, the intensive testing required to make these elements reliable. 

I wanted the aesthetic to be clean and easy to navigate, with clear visual demarcations for shifts in data. Much of this design relied on creating classes, IDs, and attributes directly from the data itself when building the elements in the script. This included party affiliations, 'Yes' or 'No' designations, index values, and number data that could be used to sort outcomes. These ended up being fairly straightforward to implement, though it became a bit more complicated for the Fresno County data. I also wanted the hero image and other design elements to feel connected, so I picked a few material design colors and used these for text, horizontal rules, and overlays/elements in the main art. The small decorative SVG icons between sections break down the main art into its two components (the CA bear and Central Valley agriculture) and serve as a visual cue for users to know when data transitions. In terms of typography, GV Wire uses Lato for body copy, so I thought using it for headings would give the page a distinctive look while still feeling connected to the main site. All the font sizes are unique to the page, as I heavily prefer using calc() over percentages or fixed sizes when trying to avoid complex media queries.

## Live Deployment

November 2018 General Election<br>
August 2019 Midterm Election<br>
March 2020 Presidential Primary Election<br>
November 2020 General Election<br>

## Deployment &amp; Update Issues

Like most living projects, this election reporting system has had a couple of bumps, but only in regard to the data available from Fresno County. In 2018, the number of rows changed once data actually went live (previously, zero-day data structure had been set as a placeholder on the Fresno County site). This led to some quick shifting of dropped rows in the dataframes and was resolved within a very frantic 10 minutes. 2019 encountered the same issue, but I was prepared from last time and had the changes waiting in the wings. For 2020, the trials were new. Firstly, no zero-day data was made available until the day of the election. When it was live, it became apparent that while the general structure was similar, there were some clearly system-breaking changes in effect. Primarily, a number of `<p>` tags had taken the place of many tables, creating a large gap in my dataframe data - somehow an absolute nightmare of structure had gotten worse. I only had a few hours to update one whole half of my system, sifting out `<p>` to the cost of organization and specificity. There simply wasn't enough time to design and test an intricate implementation of BeautifulSoup, past what had already been designed. It was unfortunate to sacrifice details it had been nice to include previously, but having a functional product was more important. Thankfully, I did get that. 2020 was also a unique year because the County changed the structure of the election results 2 separate times in the first 30 minutes of reporting. This trend held true in both the Primary and General elections.