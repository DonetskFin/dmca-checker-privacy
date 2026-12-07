<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>DMCA Checker — Privacy Policy</title>
<style>body{max-width:820px;margin:48px auto;padding:0 24px;font:17px/1.65 system-ui,-apple-system,Segoe UI,sans-serif;color:#202734;background:#fff}h1{line-height:1.2}h2{font-size:1.2em;margin-top:1.8em}a{color:#454bce}.date{color:#606a7b}</style>
</head>
<body>
<h1>DMCA Checker Privacy Policy</h1>
<p class="date">Effective date: 7 December 2026. Applies to DMCA Checker version 1.2.2.</p>
<p>This policy describes data handling by the DMCA Checker Chrome extension. The publisher responsible for the extension is identified on its Chrome Web Store listing. This version has no developer-operated collection server, advertising integration, analytics service, or telemetry endpoint.</p>
<h2>Purpose</h2>
<p>DMCA Checker checks domains and URLs that you enter for links or mentions of Lumen in Google search results. It displays the results and lets you filter, copy, or export them. A result is a search-page indicator, not a legal assessment or a complete search of all copyright complaints.</p>
<h2>Information the extension handles</h2>
<ul>
<li>The domains or URLs that you manually enter, their normalized search targets, and the checking settings you choose.</li>
<li>Text, links, pagination, and other page content from the Google search-result pages requested for your checks. The extension uses this content to detect Lumen indicators, result availability, CAPTCHA, and errors.</li>
<li>Addresses and technical identifiers of tabs used for the checking workflow. After you click the toolbar action, the active tab's URL is used to determine whether the checker can open on Google or needs another tab. The extension does not request the browser-history API or maintain a log of your general browsing.</li>
<li>Check results, progress, and temporary snapshots needed to transfer a check between its panel and report page.</li>
<li>Interface preferences, including the last selected view and theme.</li>
</ul>
<p>The extension does not ask you to create an account. It does not intentionally extract passwords, authentication cookies, payment information, private communications, or precise location. Do not enter confidential information in a domain or URL field: entered addresses are used to construct Google search queries.</p>
<h2>How information is used and transmitted</h2>
<p>When you start a check, the requested domain or URL target is sent to Google as part of an HTTPS <code>site:</code> search request. The extension reads the resulting Google pages to provide the features you requested. Panel and sidebar modes may open Google when you open the interface; the packaged report tab creates a Google worker when a check starts.</p>
<p>Google receives search requests and ordinary web-request information, such as your IP address and browser information. Google may also use its existing cookies and signed-in session through normal browser requests and may display cookie consent or CAPTCHA. The extension does not read or export your authentication cookies. Google's handling of its services is governed by <a href="https://policies.google.com/privacy">Google's Privacy Policy</a>.</p>
<p>Check lists and results are not uploaded to the publisher. There are no advertising or analytics recipients in this version. Opening result links sends the corresponding request to Google; following links on web pages is subject to those sites' own practices.</p>
<h2>Local storage and retention</h2>
<p>The active input, progress, and results are held in the checker page's memory. Temporary report-transfer data and worker-tab identifiers are stored in Chrome session storage until consumed or removed by the workflow, or cleared by Chrome when the extension session ends. The selected view is kept in extension local storage until changed or removed. Theme settings use local storage in the context where the interface is displayed, which may be the extension page or www.google.com.</p>
<p>Closing or reloading a checker ends its in-memory state. To remove extension-held preferences, remove the extension or clear its local data. Theme data written in the Google page context can also be removed by clearing the relevant site's local storage. Browser-managed Google cookies, ordinary browser history, and downloaded files are managed separately through Chrome and Google controls.</p>
<h2>Clipboard and exported files</h2>
<p>The extension writes matching results to the clipboard only when you activate its copy command. It does not read your clipboard. CSV files are created locally when you request an export. Clipboard contents and exported files remain under your control and may remain after the extension is closed or removed.</p>
<h2>Permissions</h2>
<ul>
<li><code>activeTab</code>: checks the current tab after your toolbar action to choose where to open the checker.</li>
<li><code>scripting</code>: runs packaged UI and worker scripts on Google for the requested checking workflow.</li>
<li><code>storage</code>: stores interface preferences and temporary workflow state.</li>
<li><code>clipboardWrite</code>: copies requested results to the clipboard.</li>
<li>Access to <code>https://www.google.com/*</code>: reads the Google search pages needed for your checks and detects pagination and CAPTCHA.</li>
</ul>
<h2>Limited use and sharing</h2>
<p>DMCA Checker's use of data is limited to providing its disclosed search-result checking features and complies with the Chrome Web Store User Data Policy, including its Limited Use requirements. Information handled by the extension is not sold, used for personalized advertising, or used to determine creditworthiness or for lending. The extension does not provide the publisher with remote access to your check lists or results. The only automatic third-party transmission performed by this version is the Google interaction necessary for its disclosed functionality.</p>
<h2>Support and changes</h2>
<p>For privacy questions or support, contact the publisher using the developer contact information on the DMCA Checker Chrome Web Store listing. If you send information through a support channel, that information is handled through the channel you choose, outside the extension's automatic checking workflow. Provide only the information needed for your request.</p>
<p>If data practices change in a later version, this policy and the relevant disclosures will be updated. Any new permissions or required consent will be presented through the applicable extension or browser flow.</p>
</body>
</html>
