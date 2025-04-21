<html><head></head><body><h1>API Reference</h1>
<p>This page documents the EpiDash API endpoints, request parameters, and response formats for developers who wish to integrate with or extend the dashboard.</p>
<h2>Overview</h2>
<p>The EpiDash API follows RESTful principles with JSON as the primary data format. All endpoints are located in the <code>/api/</code> directory of the application.</p>
<h2>Base URL</h2>
<p>When running locally, the base URL is:</p>
<pre><code>http://localhost/epidash/api/
</code></pre>
<p>For production deployments, replace with your domain:</p>
<pre><code>https://your-domain.com/epidash/api/
</code></pre>
<h2>Authentication</h2>
<p>The current API implementation does not require authentication. If implementing in a production environment with sensitive data, consider adding appropriate authentication mechanisms.</p>
<h2>API Endpoints</h2>
<h3>1. Get Epidemiological Data</h3>
<p>Retrieves epidemiological data based on specified filters.</p>
<h4>Endpoint</h4>
<pre><code>GET /get_data.php
</code></pre>
<h4>Parameters</h4>

Parameter | Type | Required | Description
-- | -- | -- | --
source | string | No | Data source to use: 'mock', 'database', or 'both'. Defaults to value in config.
start_date | string | No | Start date in format YYYY-MM-DD. Defaults to 2023-01-01.
end_date | string | No | End date in format YYYY-MM-DD. Defaults to 2023-12-31.
disease | string | No | Filter by disease name.
region | string | No | Filter by region name.


<h2>Error Handling</h2>
<p>The API returns appropriate HTTP status codes along with JSON error messages:</p>
<ul>
<li>200: Successful request</li>
<li>400: Bad request (invalid parameters)</li>
<li>404: Resource not found</li>
<li>405: Method not allowed</li>
<li>500: Server error</li>
</ul>
<p>Error responses include an "error" field with a descriptive message.</p>
<h2>Cross-Origin Resource Sharing (CORS)</h2>
<p>CORS is enabled by default for the API. This can be configured in the <code>.env</code> file:</p>
<pre><code>ENABLE_CORS=true
</code></pre>
<p>The API sets the following headers when CORS is enabled:</p>
<pre><code>Access-Control-Allow-Origin: *
Access-Control-Allow-Methods: GET
Access-Control-Allow-Headers: Content-Type
</code></pre>
<h2>Rate Limiting</h2>
<p>There is currently no rate limiting implemented. Consider adding rate limiting for production deployments.</p>
<h2>Examples</h2>
<h3>Example: Fetching data using JavaScript</h3>
<pre><code class="language-javascript">async function fetchEpidemicData() {
  try {
    const response = await fetch('http://your-domain.com/epidash/api/get_data.php?source=mock&amp;disease=Malaria');
    if (!response.ok) {
      throw new Error(`HTTP error! Status: ${response.status}`);
    }
    const data = await response.json();
    console.log('Fetched data:', data);
    return data;
  } catch (error) {
    console.error('Error fetching data:', error);
    throw error;
  }
}
</code></pre>
<h3>Example: Fetching data using PHP</h3>
<pre><code class="language-php">&lt;?php
function fetchEpidemicData() {
    $url = 'http://your-domain.com/epidash/api/get_data.php?source=mock&amp;disease=Malaria';
    $options = [
        'http' =&gt; [
            'header' =&gt; "Content-Type: application/json\r\n",
            'method' =&gt; 'GET'
        ]
    ];
    $context = stream_context_create($options);
    $response = file_get_contents($url, false, $context);
    
    if ($response === false) {
        throw new Exception("Error fetching data");
    }
    
    return json_decode($response, true);
}
?&gt;
</code></pre>
<h2>Future API Enhancements</h2>
<p>Planned API improvements for future versions:</p>
<ol>
<li><strong>Authentication</strong>: Implement JWT or OAuth-based authentication</li>
<li><strong>Additional Endpoints</strong>: Add endpoints for saving user preferences and views</li>
<li><strong>Data Aggregation</strong>: Provide endpoints for pre-aggregated statistical data</li>
<li><strong>Versioning</strong>: Implement API versioning (e.g., /api/v1/...)</li>
<li><strong>Documentation</strong>: Implement Swagger/OpenAPI documentation</li>
<li><strong>Caching</strong>: Add response caching for improved performance</li>
</ol>
<p>For any questions or issues related to the API, please create an issue on the GitHub repository or contact the developer directly.</p></body></html>