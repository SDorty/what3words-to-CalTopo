# what3words to CalTopo

Search and Rescue (SAR) teams typically share locations using latitude and longitude (Lat/Lon) or Universal Transverse Mercator (UTM) coordinates. When a location has no street address, a fire department or dispatch center may instead relay a what3words (W3W) address.

**CalTopo and SARTopo don’t directly support looking up a three-word address in the map search bar.** These two single-page tools convert the words to latitude and longitude and create a GeoJSON marker you can import into your map without retyping the coordinates.

## Choose a converter

- [Open the general converter](https://sdorty.github.io/what3words-to-CalTopo/) for any location. It does no boundary check.
- [Open the Santa Barbara County converter](https://sdorty.github.io/what3words-to-CalTopo/SantaBarbara.html) to pause before downloading a point outside the county’s mapped land area.

## Getting a what3words API key

Both versions require an internet connection and a [what3words API key](https://accounts.what3words.com/create-api-key) with coordinate conversion enabled.

**SAR teams may qualify for free access.** Contact [support@what3words.com](mailto:support@what3words.com) with your organization’s name and a brief description of your SAR work. Ask about emergency services access to `convert-to-coordinates`. The [standard free developer plan](https://developer.what3words.com/public-api/docs) does not include this feature.

## Make a marker

1. Paste the three words, with or without `///`, or a what3words.com link.
2. Enter your what3words API key.
3. Select **Generate marker file**. The page displays latitude and longitude and downloads a .geojson file. If the county warning appears, recheck the address. Choose **Go back** to edit it or **Generate file anyway** to proceed.
4. Import the file into your CalTopo or SARTopo map. Look for **W3W Coordinates** and check the marker against independent location information. A valid address can still be the wrong place.

## Privacy and limitations

Your browser sends the words and key directly to what3words. The page does not save your key in browser storage. Never put a key in the repository. The downloaded file contains the coordinates and the original input, including any pasted link. Review it before sharing.

The county check runs in your browser. It includes mainland and island land areas. Offshore locations and points near a boundary may trigger a warning. This tool does not correct words or verify the caller's location.

[Adapt the boundary check for another county](CUSTOMIZATION.md)
