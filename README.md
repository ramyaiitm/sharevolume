# Company Stock Data Viewer

This single-page application fetches and displays common stock shares outstanding data for SEC-listed companies using the SEC EDGAR API. It highlights the maximum and minimum shares outstanding for fiscal years greater than 2020.

## Features

-   **Dynamic Data Fetching**: Retrieves company shares outstanding data directly from the SEC EDGAR API.
-   **Max/Min Shares Display**: Clearly presents the highest and lowest shares outstanding figures with their corresponding fiscal years (for `fy > 2020`).
-   **Interactive CIK Lookup**: Allows users to view data for any 10-digit CIK by appending a query parameter to the URL.
-   **Responsive Design**: Built with Tailwind CSS for a clean and adaptive user interface across various screen sizes.
-   **Client-Side Rendering**: Updates content without a full page reload.

## Usage

1.  **Open `index.html`**: Simply open the `index.html` file in your web browser. By default, it will display data for Blackstone Inc. (CIK: 0001393818).

2.  **View Data for a Specific Company**: To fetch data for a different company, append `?CIK=<YOUR_CIK_NUMBER>` to the URL in your browser's address bar. For example:
    -   For Apple Inc.: `index.html?CIK=0001018724`
    -   For Microsoft Corp.: `index.html?CIK=0000320193`

## Technical Notes

-   **SEC API `User-Agent`**: Per SEC guidance, requests to the EDGAR API should include a descriptive `User-Agent` header. For client-side `fetch` requests, browsers typically restrict setting this header directly for cross-origin requests. Therefore, a CORS proxy (like `api.allorigins.win` used in this example) is employed, and it is assumed that the proxy server or an intermediary layer would handle passing the appropriate `User-Agent` to the SEC endpoint.
-   **Data Filtering**: Only data entries for fiscal years greater than `2020` with a valid numeric `val` are considered for the max/min calculations.

## Setup

This project is a standalone HTML file and does not require any build tools or complex setup. Just open `index.html` in your browser.