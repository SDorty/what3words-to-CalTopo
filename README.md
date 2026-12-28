# what3words to CalTopo

Turn a three-word address into a single orange GeoJSON marker for CalTopo or SARTopo. Designed for search and rescue teams.

- [Open the general converter](https://sdorty.github.io/what3words-to-CalTopo/) for any location. It does no boundary check.
- [Open the Santa Barbara County converter](https://sdorty.github.io/what3words-to-CalTopo/SantaBarbara.html) to pause before downloading a point outside the county’s mapped land area.

## Make a marker

1. Get a [what3words API key](https://accounts.what3words.com/create-api-key) with access to coordinate conversion. Check your plan’s permissions and usage limits.
2. Paste the three words, with or without ///, or a what3words.com address link. Enter your key.
3. Select **Generate marker file**. The page displays latitude and longitude and downloads a .geojson file. If the county warning appears, recheck the address. Choose **Go back** to edit it or **Generate file anyway** to proceed.
4. Import the file into your CalTopo or SARTopo map. Look for **W3W Coordinates** and check the marker against independent location information. A valid address can still be the wrong place.

## Privacy and limitations

Conversion requires internet access. Your browser sends the words and key directly to what3words. The page does not save your key in browser storage. Never put a key in the repository. The downloaded file contains the coordinates and the original input, including any pasted link. Review it before sharing.

The county check runs in your browser. It includes mainland and island land areas. Offshore locations and points near a boundary may trigger a warning. This tool does not correct words or verify the caller's location.

[Adapt the boundary check for another county](CUSTOMIZATION.md)
