<html><head></head><body><h1>Technical Documentation</h1>
<p>This document provides technical details about EpiDash's architecture, code organization, and implementation. It's intended for developers who want to understand, extend, or contribute to the project.</p>
<h2>Architecture Overview</h2>
<p>EpiDash follows a modular frontend-backend architecture with clear separation of concerns:</p>
<p><img src="https://github.com/dlangkip/epidash/raw/main/assets/img/architecture.png" alt="Architecture Diagram"></p>
<p><em>Note: Upload an architecture diagram to your wiki for better visualization</em></p>
<h3>Core Components</h3>
<ol>
<li>
<p><strong>User Interface Layer</strong></p>
<ul>
<li>HTML/CSS frontend with responsive design</li>
<li>Client-side rendering of visualizations</li>
<li>User interaction handling</li>
</ul>
</li>
<li>
<p><strong>Client Logic Layer</strong></p>
<ul>
<li>JavaScript modules for application functionality</li>
<li>Chart generation and management</li>
<li>State management and filter processing</li>
</ul>
</li>
<li>
<p><strong>API Layer</strong></p>
<ul>
<li>RESTful endpoints for data retrieval</li>
<li>Parameter handling and validation</li>
<li>Data formatting and response generation</li>
</ul>
</li>
<li>
<p><strong>Data Layer</strong></p>
<ul>
<li>PHP-based data processing</li>
<li>Mock data generation</li>
<li>Database integration (optional)</li>
</ul>
</li>
<li>
<p><strong>Storage Layer</strong></p>
<ul>
<li>MySQL database schema (for database mode)</li>
<li>File-based configuration</li>
</ul>
</li>
</ol>
<h2>Directory Structure</h2>
<pre><code>epidash/
  ├── api/                    # Backend API files
  │   ├── .env.example        # Environment variables template
  │   ├── config.php          # Configuration handling
  │   ├── connection.php      # Database connection management
  │   ├── get_data.php        # Main data retrieval endpoint
  │   └── process_data.php    # Data processing functions
  │
  ├── assets/                 # Frontend assets
  │   ├── css/                # Stylesheet files
  │   │   ├── dashboard.css   # Dashboard-specific styles
  │   │   └── style.css       # Global styles
  │   │
  │   ├── img/                # Image resources
  │   │   ├── favicon.svg     # Browser favicon
  │   │   ├── logo.svg        # Application logo
  │   │   └── ...             # Other images
  │   │
  │   └── js/                 # JavaScript modules
  │       ├── charts.js       # Chart initialization and updates
  │       ├── filters.js      # Filter handling logic
  │       ├── main.js         # Core application logic
  │       └── map.js          # Map initialization and updates
  │
  ├── data/                   # Data files and generators
  │   ├── disease_data.php    # Disease data generator
  │   └── regions.php         # Region data definitions
  │
  ├── database/               # Database files
  │   └── epidash.sql         # Database schema and seed data
  │
  ├── includes/               # Reusable PHP components
  │   ├── footer.php          # Page footer template
  │   ├── header.php          # Page header template
  │   └── sidebar.php         # Sidebar template
  │
  ├── .htaccess               # Apache server configuration
  └── index.php               # Main application entry point
</code></pre>
<h2>Key Files and Their Purpose</h2>
<h3>Backend Files</h3>

File | Purpose
-- | --
api/config.php | Loads environment variables, defines constants, sets up error handling
api/connection.php | Manages database connections and includes mock data generation
api/get_data.php | Primary API endpoint that handles data retrieval requests
api/process_data.php | Contains functions for filtering, grouping, and calculating metrics


<h2>Data Flow</h2>
<p>The application follows this data flow pattern:</p>
<ol>
<li>
<p><strong>User Interaction</strong></p>
<ul>
<li>User selects filters or date ranges</li>
<li>JavaScript event handlers capture these interactions</li>
<li>State is updated in the <code>dashboardState</code> object</li>
</ul>
</li>
<li>
<p><strong>Data Request</strong></p>
<ul>
<li>Frontend makes AJAX requests to the API</li>
<li>Requests include filter parameters</li>
<li><code>get_data.php</code> processes these requests</li>
</ul>
</li>
<li>
<p><strong>Data Processing</strong></p>
<ul>
<li>API retrieves raw data (mock or database)</li>
<li>Filters are applied server-side</li>
<li>Data is grouped if requested (daily, weekly, etc.)</li>
</ul>
</li>
<li>
<p><strong>Response Handling</strong></p>
<ul>
<li>Frontend receives JSON response</li>
<li>Data is processed client-side for visualization</li>
<li>UI components are updated with new data</li>
</ul>
</li>
<li>
<p><strong>Visualization Update</strong></p>
<ul>
<li>Chart.js instances are updated with new datasets</li>
<li>Leaflet map is refreshed with new region data</li>
<li>Tables and metrics are recalculated</li>
</ul>
</li>
</ol>
<h2>State Management</h2>
<p>EpiDash uses a centralized state object in <code>main.js</code> called <code>dashboardState</code>. This object contains:</p>
<pre><code class="language-javascript">const dashboardState = {
    filters: {
        // Current filter settings
    },
    data: {
        raw: null,      // Original unfiltered data
        filtered: null, // Data after applying filters
        metrics: {      // Calculated metrics
            // Metric values
        }
    },
    pagination: {
        // Pagination state for data tables
    },
    charts: {
        // References to Chart.js instances
    }
};
</code></pre>
<p>This state management approach:</p>
<ul>
<li>Centralizes application data</li>
<li>Makes filter application consistent</li>
<li>Simplifies chart updates</li>
<li>Allows for future enhancements like state persistence</li>
</ul>
<h2>API Endpoints</h2>
<h3>GET <code>/api/get_data.php</code></h3>
<p>Retrieves epidemiological data based on provided parameters.</p>
<p><strong>Parameters:</strong></p>
<ul>
<li><code>source</code> (string): Data source to use ('mock', 'database', or 'both')</li>
<li><code>start_date</code> (string): Start date in YYYY-MM-DD format</li>
<li><code>end_date</code> (string): End date in YYYY-MM-DD format</li>
<li><code>disease</code> (string, optional): Filter by specific disease</li>
<li><code>region</code> (string, optional): Filter by specific region</li>
</ul>
<p><strong>Response:</strong></p>
<pre><code class="language-json">[
  {
    "date": "2023-01-15",
    "region": "Nairobi",
    "disease": "Malaria",
    "age_group": "25-44",
    "gender": "female",
    "cases": 45,
    "recoveries": 40,
    "deaths": 1,
    "active": 4
  },
  // Additional records...
]
</code></pre>
<h3>GET <code>/api/config_status.php</code></h3>
<p>Retrieves configuration settings safe for client exposure.</p>
<p><strong>Response:</strong></p>
<pre><code class="language-json">{
  "defaultDataSource": "mock",
  "allowSourceSwitching": true,
  "availableSources": ["mock", "database", "both"],
  "version": "1.0.0",
  "appName": "EpiDash"
}
</code></pre>
<h2>Mock Data Generation</h2>
<p>The system generates realistic mock data in <code>connection.php</code> through the <code>generateMockData()</code> function. This data generator:</p>
<ol>
<li>Uses realistic disease distributions based on Kenya's epidemiological profile</li>
<li>Incorporates seasonality patterns for applicable diseases</li>
<li>Distributes cases across regions according to population density</li>
<li>Creates age and gender distributions that reflect real-world patterns</li>
<li>Calculates realistic recovery and mortality rates based on disease characteristics</li>
</ol>
<p>This approach provides realistic data visualization without requiring a database connection.</p>
<h2>Database Schema</h2>
<p>When using the database mode, EpiDash uses the following core tables:</p>
<h3>Regions Table</h3>
<pre><code class="language-sql">CREATE TABLE regions (
    region_code VARCHAR(10) PRIMARY KEY,
    region_name VARCHAR(100) NOT NULL,
    latitude DECIMAL(10, 8) NULL,
    longitude DECIMAL(11, 8) NULL,
    population INT UNSIGNED NULL
);
</code></pre>
<h3>Diseases Table</h3>
<pre><code class="language-sql">CREATE TABLE diseases (
    disease_id INT AUTO_INCREMENT PRIMARY KEY,
    disease_name VARCHAR(100) NOT NULL,
    category VARCHAR(50) NULL,
    is_seasonal BOOLEAN DEFAULT FALSE
);
</code></pre>
<h3>Epidemiological Data Table</h3>
<pre><code class="language-sql">CREATE TABLE epidemiological_data (
    data_id BIGINT AUTO_INCREMENT PRIMARY KEY,
    date_recorded DATE NOT NULL,
    region_code VARCHAR(10) NOT NULL,
    disease_id INT NOT NULL,
    age_group_id INT NOT NULL,
    gender ENUM('male', 'female', 'other') NOT NULL,
    cases INT UNSIGNED NOT NULL DEFAULT 0,
    recoveries INT UNSIGNED NOT NULL DEFAULT 0,
    deaths INT UNSIGNED NOT NULL DEFAULT 0,
    active INT UNSIGNED NOT NULL DEFAULT 0,
    FOREIGN KEY (region_code) REFERENCES regions(region_code),
    FOREIGN KEY (disease_id) REFERENCES diseases(disease_id),
    FOREIGN KEY (age_group_id) REFERENCES age_groups(age_group_id)
);
</code></pre>
<p>See the complete schema in <code>database/epidash.sql</code> including additional tables and relationships.</p>
<h2>Visualization Implementation</h2>
<h3>Chart.js Implementation</h3>
<p>EpiDash uses Chart.js for all chart visualizations. Key implementation details:</p>
<ol>
<li>
<p><strong>Chart Initialization</strong></p>
<ul>
<li>Charts are initialized in <code>charts.js</code> with baseline configurations</li>
<li>Each chart has a dedicated initialization function (e.g., <code>initializeTrendsChart()</code>)</li>
</ul>
</li>
<li>
<p><strong>Dynamic Updates</strong></p>
<ul>
<li>Chart updates occur when filters change or new data arrives</li>
<li>Update functions rebuild datasets while preserving chart instances</li>
</ul>
</li>
<li>
<p><strong>Chart Types Used</strong></p>
<ul>
<li>Line charts for time-series data (trends, recovery timeline)</li>
<li>Bar charts for comparisons (regional distribution)</li>
<li>Pie charts for proportional data (age distribution)</li>
</ul>
</li>
</ol>
<h3>Leaflet.js for Geographic Visualization</h3>
<p>The map functionality leverages Leaflet.js with these key features:</p>
<ol>
<li>
<p><strong>Choropleth Implementation</strong></p>
<ul>
<li>Regions colored based on case counts</li>
<li>Color scale provides intuitive visualization of intensity</li>
</ul>
</li>
<li>
<p><strong>Interactive Elements</strong></p>
<ul>
<li>Hover states show region name and case count</li>
<li>Click events zoom to specific regions</li>
<li>Pan and zoom controls for map navigation</li>
</ul>
</li>
<li>
<p><strong>GeoJSON Integration</strong></p>
<ul>
<li>Region boundaries loaded from GeoJSON file</li>
<li>Data dynamically bound to geographic features</li>
</ul>
</li>
</ol>
<h2>Performance Considerations</h2>
<p>EpiDash implements several optimizations for smooth performance:</p>
<ol>
<li>
<p><strong>Data Processing Efficiency</strong></p>
<ul>
<li>Server-side filtering reduces data transfer</li>
<li>Client-side state management minimizes API calls</li>
</ul>
</li>
<li>
<p><strong>Pagination</strong></p>
<ul>
<li>Table data is paginated to handle large datasets</li>
<li>Only visible page data is rendered</li>
</ul>
</li>
<li>
<p><strong>Responsiveness</strong></p>
<ul>
<li>CSS is optimized for minimal reflows</li>
<li>Debounced event handlers prevent excessive processing</li>
</ul>
</li>
<li>
<p><strong>Asset Loading</strong></p>
<ul>
<li>CSS and JavaScript files are organized for efficient loading</li>
<li>External libraries loaded from CDNs with appropriate caching</li>
</ul>
</li>
</ol>
<h2>Extending the Dashboard</h2>
<h3>Adding a New Visualization</h3>
<p>To add a new chart type:</p>
<ol>
<li>
<p>Create initialization function in <code>charts.js</code>:</p>
<pre><code class="language-javascript">function initializeNewChart() {
    const ctx = document.getElementById('new-chart').getContext('2d');
    dashboardState.charts.newChart = new Chart(ctx, {
        // Chart configuration
    });
}
</code></pre>
</li>
<li>
<p>Add update function:</p>
<pre><code class="language-javascript">function updateNewChart() {
    const { filtered } = dashboardState.data;
    const chart = dashboardState.charts.newChart;
    
    // Process data and update chart
    chart.update();
}
</code></pre>
</li>
<li>
<p>Add function calls in <code>main.js</code>:</p>
<pre><code class="language-javascript">function initializeCharts() {
    // Existing initializations
    initializeNewChart();
}

function updateCharts() {
    // Existing updates
    updateNewChart();
}
</code></pre>
</li>
<li>
<p>Add HTML canvas in <code>index.php</code>:</p>
<pre><code class="language-html">&lt;div class="chart-container"&gt;
    &lt;h2&gt;New Visualization&lt;/h2&gt;
    &lt;div class="chart-wrapper"&gt;
        &lt;canvas id="new-chart"&gt;&lt;/canvas&gt;
    &lt;/div&gt;
&lt;/div&gt;
</code></pre>
</li>
</ol>
<h3>Adding a New Filter</h3>
<p>To add a new filter type:</p>
<ol>
<li>
<p>Add HTML in <code>sidebar.php</code>:</p>
<pre><code class="language-html">&lt;div class="filter-group"&gt;
    &lt;label for="new-filter"&gt;New Filter:&lt;/label&gt;
    &lt;select id="new-filter" class="filter-control"&gt;
        &lt;option value="all"&gt;All Options&lt;/option&gt;
        &lt;option value="option1"&gt;Option 1&lt;/option&gt;
        &lt;option value="option2"&gt;Option 2&lt;/option&gt;
    &lt;/select&gt;
&lt;/div&gt;
</code></pre>
</li>
<li>
<p>Update the state object in <code>main.js</code>:</p>
<pre><code class="language-javascript">const dashboardState = {
    filters: {
        // Existing filters
        newFilter: 'all'
    },
    // Rest of state
};
</code></pre>
</li>
<li>
<p>Add event listener in <code>setupEventListeners()</code>:</p>
<pre><code class="language-javascript">document.getElementById('new-filter').addEventListener('change', event =&gt; {
    dashboardState.filters.newFilter = event.target.value;
});
</code></pre>
</li>
<li>
<p>Update the filter logic in <code>applyFilters()</code>:</p>
<pre><code class="language-javascript">function applyFilters() {
    // Existing filter logic
    
    // Add new filter condition
    if (newFilter !== 'all') {
        filtered = filtered.filter(item =&gt; item.newFilterProperty === newFilter);
    }
}
</code></pre>
</li>
</ol>
<h2>Browser Compatibility</h2>
<p>EpiDash is designed to work with:</p>
<ul>
<li>Chrome 70+</li>
<li>Firefox 60+</li>
<li>Safari 12+</li>
<li>Edge 79+</li>
<li>Opera 60+</li>
</ul>
<p>The dashboard may work on older browsers but with limited functionality or visual inconsistencies.</p>
<h2>Security Considerations</h2>
<p>The dashboard implements several security measures:</p>
<ol>
<li>
<p><strong>Input Validation</strong></p>
<ul>
<li>All API parameters are validated before use</li>
<li>Dates are checked for proper format</li>
<li>Numeric values are validated</li>
</ul>
</li>
<li>
<p><strong>Output Sanitization</strong></p>
<ul>
<li>Data is sanitized before returned to the client</li>
<li>HTML special characters are escaped</li>
</ul>
</li>
<li>
<p><strong>Environment Variables</strong></p>
<ul>
<li>Sensitive configuration is stored in .env files</li>
<li>.env files are excluded from version control</li>
</ul>
</li>
<li>
<p><strong>Error Handling</strong></p>
<ul>
<li>Errors are logged but not exposed to clients in production</li>
<li>Custom error messages prevent information disclosure</li>
</ul>
</li>
</ol>
<h2>Known Limitations</h2>
<p>Current limitations that developers should be aware of:</p>
<ol>
<li>No authentication system is implemented (planned for future)</li>
<li>Large datasets may cause performance issues in the browser</li>
<li>Mobile view has limited functionality on very small screens</li>
<li>No offline mode support</li>
<li>Limited browser storage utilization for persistent state</li>
</ol>
<h2>Future Development Considerations</h2>
<p>Areas for potential technical enhancement:</p>
<ol>
<li>
<p><strong>Frontend Framework</strong></p>
<ul>
<li>Consider migrating to React or Vue for more complex UI requirements</li>
<li>Implement component-based architecture</li>
</ul>
</li>
<li>
<p><strong>Backend Enhancements</strong></p>
<ul>
<li>Add caching layer for improved performance</li>
<li>Implement GraphQL for more flexible data queries</li>
</ul>
</li>
<li>
<p><strong>Data Processing</strong></p>
<ul>
<li>Add support for more advanced statistical analysis</li>
<li>Implement predictive modeling capabilities</li>
</ul>
</li>
<li>
<p><strong>Security</strong></p>
<ul>
<li>Add user authentication and authorization</li>
<li>Implement API rate limiting</li>
</ul>
</li>
</ol>
<h2>Contributing Guidelines</h2>
<p>When contributing to EpiDash, please follow these technical guidelines:</p>
<ol>
<li>Follow the existing code style and organization</li>
<li>Add comments to explain complex logic</li>
<li>Create unit tests for new functionality</li>
<li>Keep dependencies minimal and justified</li>
<li>Document API changes in this technical documentation</li>
</ol>
<p>For more information on contributing, see the [[Contributing Guidelines]] page.</p>
<h2>Troubleshooting Development Issues</h2>
<h3>API Returns No Data</h3>
<p>Possible causes and solutions:</p>
<ul>
<li>Check your <code>.env</code> configuration</li>
<li>Verify database connectivity if using database mode</li>
<li>Ensure date ranges are valid</li>
<li>Check server error logs for PHP errors</li>
</ul>
<h3>Visualization Not Rendering</h3>
<p>Possible causes and solutions:</p>
<ul>
<li>Check browser console for JavaScript errors</li>
<li>Verify the canvas element exists with correct ID</li>
<li>Ensure data is being correctly formatted for Chart.js</li>
<li>Test with a simple static dataset to isolate the issue</li>
</ul>
<h3>Changes Not Reflecting</h3>
<p>Possible causes and solutions:</p>
<ul>
<li>Clear browser cache or use private browsing</li>
<li>Check if your web server has caching enabled</li>
<li>Verify file paths and includes</li>
<li>Check for JavaScript console errors</li>
</ul>
<h2>Further References</h2>
<p>For more information on the technologies used:</p>
<ul>
<li><a href="https://www.chartjs.org/docs/latest/">Chart.js Documentation</a></li>
<li><a href="https://leafletjs.com/reference.html">Leaflet.js Documentation</a></li>
<li><a href="https://www.php.net/docs.php">PHP Documentation</a></li>
<li><a href="https://dev.mysql.com/doc/">MySQL Documentation</a></li>
</ul></body></html>