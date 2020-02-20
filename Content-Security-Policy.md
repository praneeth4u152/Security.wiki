https://www.sitepoint.com/improving-web-security-with-the-content-security-policy/
https://www.code-sample.com/2017/11/angular-security-xss-csrf.html

Content Security Policy is all about what are external resources to be trusted inorder to avoid XSS issue

CSP can be implemented using 2 ways
with HTTP headers
with meta tags in your HTML

CSP HttpHeaders has following directives
default-src
script-src
object-src
style-src
img-src
media-src
frame-src
font-src
connect-src

default-src                   // Rules applied to any directives not listed below
  'self'                      // Can access resources on the host domain
  [https://cash.squarecdn.com;](https://cash.squarecdn.com;) // Can access the CDN

style-src                     // Explicitly defined directives do not inherit from `default-src`
  'self'                      // We must re-state everything that should be allowed
  'unsafe-inline'             // Allow inline CSS styles
  https://cash.squarecdn.com; // Allow CSS from the CDN

img-src
  'self'
  data:                       // Allow data URIs (inline images)
  https://cash.squarecdn.com
  https://images.squareup.com
  https://www.facebook.com;   // Facebook Connect Library

frame-src
  'self'
  https://www.facebook.com    // Facebook Connect Library
  https://www.google.com      // For Google Remarketing Code
  https://www.google.ca       // For Google Remarketing Code
  squarecash:;                // Allow iframes to open Cash iOS App URLs (deep linking to app)

script-src
  'self'
  'nonce-YLMZop38Ktla8/hmmA==' // Script Nonce. For inline <script> tags
  'unsafe-inline'              // For Safari, Allow inline scripts initially, we turn them off later
  https://cash.squarecdn.com
  https://connect.facebook.net // Facebook Connect Library
  https://ajax.googleapis.com
  https://www.google-analytics.com
  https://www.googleadservices.com
  squarecash:;                 // Also required for iOS App Deep Linking

report-uri
  /event/csp-report            // Path where Violation Reports are sent

Ex: load resource from current domain in html 

Content-Security-Policy:    default-src 'self';
	ifwe rovide above policy and if we try to load any resource like jquery plugin from remote server page blocks this load of plugin
	
Ex:
Content-Security-Policy:    default-src 'self'; 
                            style-src 'self' http://cdn.example.com; 
                            script-src http://cdn.example.com;
							
 <meta http-equiv="Content-Security-Policy" 
			content="default-src 'self' 'unsafe-eval'; style-src 'self' 'unsafe-inline'; script-src 'self' https://cdnjs.cloudflare.com 'unsafe-inline' 'unsafe-eval';">

	
Configure  web server to return an appropriate Content-Security-Policy HTTP header so that XSS issues gets sanitizes

Angular applications must follow the same security principles as regular web applications -
1.     You should avoid direct use of the DOM APIs.
2.     You should enable Content Security Policy (CSP) and configure your web server to return appropriate CSP HTTP headers.
3.     You should Use the offline template compiler.
4.     You should Use Server Side XSS protection.
5.     You should Use DOM Sanitizer.
6.     You should Preventing CSRF or XSRF attacks.