## Background

GV Wire is a small independent news organization based out of the Central Valley of California, where 2018 promised to host some incredibly contentious elections. With a limited staff and a lot of territory to cover on election night, freeing up GV Wire's reporters was a major priority. Additionally, most local news sources in my area input vote results by hand, meaning automated, up-to-the-minute numbers would provide a competitive edge. The news team wanted to report on statewide and Fresno County results, which seemed to indicate I would only have to find a way to collect, store, and display data from two sources.

This project request arrived on my desk amidst 80 hour weeks of development for the Granville Homes consumer-facing and sales-facing websites. Consequently, it didn't get started until 3 weeks before the election. Discovery was necessarily fast and intense, but expedited by the fact that the California Secretary of State offers an elections API served in a variety of formats, including some beautifully organized JSON. The Fresno County election results website was basically the opposite, meaning it was going to take a lot of moving pieces to get the data in a form I could actually use. I was still riding high on the thrill of subjugating PHP to my will, and using that intensity as a springboard, I thought this project would be a perfect opportunity to try my hand at Python. I'd initially hoped to deploy the final product using PHP (I have a deep love for the stability of server-side scripting), but I ran up against the clock and had to commit to a full Javascript implementation. To complicate the situation, my favorite sysadmin/programmer was headed out of the country for two weeks, so I requested an install of Anaconda on the server and tried not to think about the fact there was no safety net.

## Data

After connecting to the Secretary of State API, incorporating that data only required the thorough identification of the JSON structure and writing the proper key/value calls. I tackled this portion first to establish a proof of concept and give myself time to puzzle out how I wanted to rebuild the Fresno County data. After some research, I decided on using BeautifulSoup to scrape the HTML and Pandas to reinterpret that data to a format I could use. By far, the most difficult part of this project was parsing and reorganizing the reported data from the Fresno County Registrar of Voters. This site, though effective in displaying results on the surface, utilizes tables with utter brute force and a complete disregard for the organizational abilities of table structure. On the entire page, there was one ID. Thankfully, it was on the enclosing div that contained all the tables, meaning I could easily limit my soup. The structure rather evades description, so I'll include an example of the code for a single race: 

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

To further complicate things, there was no zero-data page available for Fresno County until 2 days before the results went live, so I had to build my concept around the June 5th primary results page. Ultimately, I ended up needing only about 20 of the 200+ data frames produced by outputting the filtered soup to Pandas - there's a printout in my file drawer with all the arrays numbered. To view how I ultimately cleaned up and rebuilt the data from this page, take a look at the fcrov_data.py file, which is (hopefully) thoroughly commented. 

## Design

With a near 50/50 split between mobile and desktop traffic, both layouts had to be given equal priority, with an emphasis on a snappy page load and stable CSS. The addition of live filtering eliminated the need for other interactive elements (i.e. accordions or anchor links) and, subsequently, the intensive testing required to make these elements reliable. I wanted the aesthetic to be clean and easy to navigate, with clear visual demarcations for shifts in data. Much of this design relied on creating classes, IDs, and attributes directly from the data itself when building the elements in the script. This included party affiliations, 'Yes' or 'No' designations, index values, and number data that could be used to sort outcomes.

## Live Deployment