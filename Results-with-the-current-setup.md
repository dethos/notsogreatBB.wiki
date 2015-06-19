With the current configurations ZAP gives the following results for this project:

```xml

<?xml version="1.0" encoding="UTF-8"?>
<OWASPZAPReport generated="Fri, 19 Jun 2015 18:01:23" version="2.4.0">
    <site host="127.0.0.1" name="http://127.0.0.1:30000" port="30000" ssl="false">
        <alerts>
            <alertitem>
                <pluginid>10016</pluginid>
                <alert>Web Browser XSS Protection Not Enabled</alert>
                <riskcode>1</riskcode>
                <confidence>2</confidence>
                <riskdesc>Low (Medium)</riskdesc>
                <desc>Web Browser XSS Protection is not enabled, or is disabled by the configuration of the 'X-XSS-Protection' HTTP response header on the web server
        </desc>
                <uri>http://127.0.0.1:30000/assets/application.css</uri>
                <param/>
                <attack/>
                <otherinfo>The X-XSS-Protection HTTP response header allows the web server to enable or disable the web browser's XSS protection mechanism. The following values would attempt to enable it: 
X-XSS-Protection: 1; mode=block
X-XSS-Protection: 1; report=http://www.example.com/xss
The following values would disable it:
X-XSS-Protection: 0
The X-XSS-Protection HTTP response header is currently supported on Internet Explorer, Chrome and Safari (WebKit).
Note that this alert is only raised if the response body could potentially contain an XSS payload (with a text-based content type, with a non-zero length).</otherinfo>
                <solution>Ensure that the web browser's XSS filter is enabled, by setting the X-XSS-Protection HTTP response header to '1'.
        </solution>
                <otherinfo>The X-XSS-Protection HTTP response header allows the web server to enable or disable the web browser's XSS protection mechanism. The following values would attempt to enable it: 
        X-XSS-Protection: 1; mode=block
        X-XSS-Protection: 1; report=http://www.example.com/xss
        The following values would disable it:
        X-XSS-Protection: 0
        The X-XSS-Protection HTTP response header is currently supported on Internet Explorer, Chrome and Safari (WebKit).
        Note that this alert is only raised if the response body could potentially contain an XSS payload (with a text-based content type, with a non-zero length).
        </otherinfo>
                <reference>https://www.owasp.org/index.php/XSS_(Cross_Site_Scripting)_Prevention_Cheat_Sheet
        https://blog.veracode.com/2014/03/guidelines-for-setting-security-headers/
        </reference>
                <cweid>933</cweid>
                <wascid>14</wascid>
            </alertitem>
            <alertitem>
                <pluginid>10021</pluginid>
                <alert>X-Content-Type-Options Header Missing</alert>
                <riskcode>1</riskcode>
                <confidence>2</confidence>
                <riskdesc>Low (Medium)</riskdesc>
                <desc>The Anti-MIME-Sniffing header X-Content-Type-Options was not set to 'nosniff'. This allows older versions of Internet Explorer and Chrome to perform MIME-sniffing on the response body, potentially causing the response body to be interpreted and displayed as a content type other than the declared content type. Current (early 2014) and legacy versions of Firefox will use the declared content type (if one is set), rather than performing MIME-sniffing.
        </desc>
                <uri>http://127.0.0.1:30000/assets/application.css</uri>
                <param/>
                <attack/>
                <otherinfo>This issue still applies to error type pages (401, 403, 500, etc) as those pages are often still affected by injection issues, in which case there is still concern for browsers sniffing pages away from their actual content type.</otherinfo>
                <solution>Ensure that the application/web server sets the Content-Type header appropriately, and that it sets the X-Content-Type-Options header to 'nosniff' for all web pages.
        If possible, ensure that the end user uses a standards-compliant and modern web browser that does not perform MIME-sniffing at all, or that can be directed by the web application/web server to not perform MIME-sniffing.
        </solution>
                <otherinfo>This issue still applies to error type pages (401, 403, 500, etc) as those pages are often still affected by injection issues, in which case there is still concern for browsers sniffing pages away from their actual content type.
        </otherinfo>
                <reference>http://msdn.microsoft.com/en-us/library/ie/gg622941%28v=vs.85%29.aspx
        https://www.owasp.org/index.php/List_of_useful_HTTP_headers
        </reference>
                <wascid>15</wascid>
            </alertitem>
            <alertitem>
                <pluginid>10020</pluginid>
                <alert>X-Frame-Options Header Not Set</alert>
                <riskcode>2</riskcode>
                <confidence>2</confidence>
                <riskdesc>Medium (Medium)</riskdesc>
                <desc>X-Frame-Options header is not included in the HTTP response to protect against 'ClickJacking' attacks.
        </desc>
                <uri>http://127.0.0.1:30000/assets/application.css</uri>
                <param/>
                <attack/>
                <otherinfo/>
                <solution>Most modern Web browsers support the X-Frame-Options HTTP header. Ensure it's set on all web pages returned by your site (if you expect the page to be framed only by pages on your server (e.g. it's part of a FRAMESET) then you'll want to use SAMEORIGIN, otherwise if you never expect the page to be framed, you should use DENY.  ALLOW-FROM allows specific websites to frame the web page in supported web browsers).
        </solution>
                <reference>http://blogs.msdn.com/b/ieinternals/archive/2010/03/30/combating-clickjacking-with-x-frame-options.aspx
        </reference>
            </alertitem>
            <alertitem>
                <pluginid>10016</pluginid>
                <alert>Web Browser XSS Protection Not Enabled</alert>
                <riskcode>1</riskcode>
                <confidence>2</confidence>
                <riskdesc>Low (Medium)</riskdesc>
                <desc>Web Browser XSS Protection is not enabled, or is disabled by the configuration of the 'X-XSS-Protection' HTTP response header on the web server
        </desc>
                <uri>http://127.0.0.1:30000/assets/application.js</uri>
                <param/>
                <attack/>
                <otherinfo>The X-XSS-Protection HTTP response header allows the web server to enable or disable the web browser's XSS protection mechanism. The following values would attempt to enable it: 
X-XSS-Protection: 1; mode=block
X-XSS-Protection: 1; report=http://www.example.com/xss
The following values would disable it:
X-XSS-Protection: 0
The X-XSS-Protection HTTP response header is currently supported on Internet Explorer, Chrome and Safari (WebKit).
Note that this alert is only raised if the response body could potentially contain an XSS payload (with a text-based content type, with a non-zero length).</otherinfo>
                <solution>Ensure that the web browser's XSS filter is enabled, by setting the X-XSS-Protection HTTP response header to '1'.
        </solution>
                <otherinfo>The X-XSS-Protection HTTP response header allows the web server to enable or disable the web browser's XSS protection mechanism. The following values would attempt to enable it: 
        X-XSS-Protection: 1; mode=block
        X-XSS-Protection: 1; report=http://www.example.com/xss
        The following values would disable it:
        X-XSS-Protection: 0
        The X-XSS-Protection HTTP response header is currently supported on Internet Explorer, Chrome and Safari (WebKit).
        Note that this alert is only raised if the response body could potentially contain an XSS payload (with a text-based content type, with a non-zero length).
        </otherinfo>
                <reference>https://www.owasp.org/index.php/XSS_(Cross_Site_Scripting)_Prevention_Cheat_Sheet
        https://blog.veracode.com/2014/03/guidelines-for-setting-security-headers/
        </reference>
                <cweid>933</cweid>
                <wascid>14</wascid>
            </alertitem>
            <alertitem>
                <pluginid>10021</pluginid>
                <alert>X-Content-Type-Options Header Missing</alert>
                <riskcode>1</riskcode>
                <confidence>2</confidence>
                <riskdesc>Low (Medium)</riskdesc>
                <desc>The Anti-MIME-Sniffing header X-Content-Type-Options was not set to 'nosniff'. This allows older versions of Internet Explorer and Chrome to perform MIME-sniffing on the response body, potentially causing the response body to be interpreted and displayed as a content type other than the declared content type. Current (early 2014) and legacy versions of Firefox will use the declared content type (if one is set), rather than performing MIME-sniffing.
        </desc>
                <uri>http://127.0.0.1:30000/assets/application.js</uri>
                <param/>
                <attack/>
                <otherinfo>This issue still applies to error type pages (401, 403, 500, etc) as those pages are often still affected by injection issues, in which case there is still concern for browsers sniffing pages away from their actual content type.</otherinfo>
                <solution>Ensure that the application/web server sets the Content-Type header appropriately, and that it sets the X-Content-Type-Options header to 'nosniff' for all web pages.
        If possible, ensure that the end user uses a standards-compliant and modern web browser that does not perform MIME-sniffing at all, or that can be directed by the web application/web server to not perform MIME-sniffing.
        </solution>
                <otherinfo>This issue still applies to error type pages (401, 403, 500, etc) as those pages are often still affected by injection issues, in which case there is still concern for browsers sniffing pages away from their actual content type.
        </otherinfo>
                <reference>http://msdn.microsoft.com/en-us/library/ie/gg622941%28v=vs.85%29.aspx
        https://www.owasp.org/index.php/List_of_useful_HTTP_headers
        </reference>
                <wascid>15</wascid>
            </alertitem>
            <alertitem>
                <pluginid>10020</pluginid>
                <alert>X-Frame-Options Header Not Set</alert>
                <riskcode>2</riskcode>
                <confidence>2</confidence>
                <riskdesc>Medium (Medium)</riskdesc>
                <desc>X-Frame-Options header is not included in the HTTP response to protect against 'ClickJacking' attacks.
        </desc>
                <uri>http://127.0.0.1:30000/assets/application.js</uri>
                <param/>
                <attack/>
                <otherinfo/>
                <solution>Most modern Web browsers support the X-Frame-Options HTTP header. Ensure it's set on all web pages returned by your site (if you expect the page to be framed only by pages on your server (e.g. it's part of a FRAMESET) then you'll want to use SAMEORIGIN, otherwise if you never expect the page to be framed, you should use DENY.  ALLOW-FROM allows specific websites to frame the web page in supported web browsers).
        </solution>
                <reference>http://blogs.msdn.com/b/ieinternals/archive/2010/03/30/combating-clickjacking-with-x-frame-options.aspx
        </reference>
            </alertitem>
            <alertitem>
                <pluginid>10010</pluginid>
                <alert>Cookie set without HttpOnly flag</alert>
                <riskcode>1</riskcode>
                <confidence>2</confidence>
                <riskdesc>Low (Medium)</riskdesc>
                <desc>A cookie has been set without the HttpOnly flag, which means that the cookie can be accessed by JavaScript. If a malicious script can be run on this page then the cookie will be accessible and can be transmitted to another site. If this is a session cookie then session hijacking may be possible.
        </desc>
                <uri>http://127.0.0.1:30000/users</uri>
                <param>request_method=POST; path=/</param>
                <attack/>
                <evidence>request_method=POST; path=/</evidence>
                <otherinfo/>
                <solution>Ensure that the HttpOnly flag is set for all cookies.
        </solution>
                <reference>www.owasp.org/index.php/HttpOnly
        </reference>
                <wascid>13</wascid>
            </alertitem>
            <alertitem>
                <pluginid>10010</pluginid>
                <alert>Cookie set without HttpOnly flag</alert>
                <riskcode>1</riskcode>
                <confidence>2</confidence>
                <riskdesc>Low (Medium)</riskdesc>
                <desc>A cookie has been set without the HttpOnly flag, which means that the cookie can be accessed by JavaScript. If a malicious script can be run on this page then the cookie will be accessible and can be transmitted to another site. If this is a session cookie then session hijacking may be possible.
        </desc>
                <uri>http://127.0.0.1:30000/</uri>
                <param>request_method=; path=/; max-age=0; expires=Thu, 01 Jan 1970 00:00:00 -0000</param>
                <attack/>
                <evidence>request_method=; path=/; max-age=0; expires=Thu, 01 Jan 1970 00:00:00 -0000</evidence>
                <otherinfo/>
                <solution>Ensure that the HttpOnly flag is set for all cookies.
        </solution>
                <reference>www.owasp.org/index.php/HttpOnly
        </reference>
                <wascid>13</wascid>
            </alertitem>
            <alertitem>
                <pluginid>10010</pluginid>
                <alert>Cookie set without HttpOnly flag</alert>
                <riskcode>1</riskcode>
                <confidence>2</confidence>
                <riskdesc>Low (Medium)</riskdesc>
                <desc>A cookie has been set without the HttpOnly flag, which means that the cookie can be accessed by JavaScript. If a malicious script can be run on this page then the cookie will be accessible and can be transmitted to another site. If this is a session cookie then session hijacking may be possible.
        </desc>
                <uri>http://127.0.0.1:30000/users/sign_in</uri>
                <param>request_method=POST; path=/</param>
                <attack/>
                <evidence>request_method=POST; path=/</evidence>
                <otherinfo/>
                <solution>Ensure that the HttpOnly flag is set for all cookies.
        </solution>
                <reference>www.owasp.org/index.php/HttpOnly
        </reference>
                <wascid>13</wascid>
            </alertitem>
            <alertitem>
                <pluginid>10010</pluginid>
                <alert>Cookie set without HttpOnly flag</alert>
                <riskcode>1</riskcode>
                <confidence>2</confidence>
                <riskdesc>Low (Medium)</riskdesc>
                <desc>A cookie has been set without the HttpOnly flag, which means that the cookie can be accessed by JavaScript. If a malicious script can be run on this page then the cookie will be accessible and can be transmitted to another site. If this is a session cookie then session hijacking may be possible.
        </desc>
                <uri>http://127.0.0.1:30000/users/sign_out</uri>
                <param>request_method=DELETE; path=/</param>
                <attack/>
                <evidence>request_method=DELETE; path=/</evidence>
                <otherinfo/>
                <solution>Ensure that the HttpOnly flag is set for all cookies.
        </solution>
                <reference>www.owasp.org/index.php/HttpOnly
        </reference>
                <wascid>13</wascid>
            </alertitem>
            <alertitem>
                <pluginid>10010</pluginid>
                <alert>Cookie set without HttpOnly flag</alert>
                <riskcode>1</riskcode>
                <confidence>2</confidence>
                <riskdesc>Low (Medium)</riskdesc>
                <desc>A cookie has been set without the HttpOnly flag, which means that the cookie can be accessed by JavaScript. If a malicious script can be run on this page then the cookie will be accessible and can be transmitted to another site. If this is a session cookie then session hijacking may be possible.
        </desc>
                <uri>http://127.0.0.1:30000/forums</uri>
                <param>request_method=POST; path=/</param>
                <attack/>
                <evidence>request_method=POST; path=/</evidence>
                <otherinfo/>
                <solution>Ensure that the HttpOnly flag is set for all cookies.
        </solution>
                <reference>www.owasp.org/index.php/HttpOnly
        </reference>
                <wascid>13</wascid>
            </alertitem>
            <alertitem>
                <pluginid>10010</pluginid>
                <alert>Cookie set without HttpOnly flag</alert>
                <riskcode>1</riskcode>
                <confidence>2</confidence>
                <riskdesc>Low (Medium)</riskdesc>
                <desc>A cookie has been set without the HttpOnly flag, which means that the cookie can be accessed by JavaScript. If a malicious script can be run on this page then the cookie will be accessible and can be transmitted to another site. If this is a session cookie then session hijacking may be possible.
        </desc>
                <uri>http://127.0.0.1:30000/forums/1</uri>
                <param>request_method=; path=/; max-age=0; expires=Thu, 01 Jan 1970 00:00:00 -0000</param>
                <attack/>
                <evidence>request_method=; path=/; max-age=0; expires=Thu, 01 Jan 1970 00:00:00 -0000</evidence>
                <otherinfo/>
                <solution>Ensure that the HttpOnly flag is set for all cookies.
        </solution>
                <reference>www.owasp.org/index.php/HttpOnly
        </reference>
                <wascid>13</wascid>
            </alertitem>
            <alertitem>
                <pluginid>10010</pluginid>
                <alert>Cookie set without HttpOnly flag</alert>
                <riskcode>1</riskcode>
                <confidence>2</confidence>
                <riskdesc>Low (Medium)</riskdesc>
                <desc>A cookie has been set without the HttpOnly flag, which means that the cookie can be accessed by JavaScript. If a malicious script can be run on this page then the cookie will be accessible and can be transmitted to another site. If this is a session cookie then session hijacking may be possible.
        </desc>
                <uri>http://127.0.0.1:30000/messages</uri>
                <param>request_method=POST; path=/</param>
                <attack/>
                <evidence>request_method=POST; path=/</evidence>
                <otherinfo/>
                <solution>Ensure that the HttpOnly flag is set for all cookies.
        </solution>
                <reference>www.owasp.org/index.php/HttpOnly
        </reference>
                <wascid>13</wascid>
            </alertitem>
            <alertitem>
                <pluginid>10010</pluginid>
                <alert>Cookie set without HttpOnly flag</alert>
                <riskcode>1</riskcode>
                <confidence>2</confidence>
                <riskdesc>Low (Medium)</riskdesc>
                <desc>A cookie has been set without the HttpOnly flag, which means that the cookie can be accessed by JavaScript. If a malicious script can be run on this page then the cookie will be accessible and can be transmitted to another site. If this is a session cookie then session hijacking may be possible.
        </desc>
                <uri>http://127.0.0.1:30000/messages/1</uri>
                <param>request_method=; path=/; max-age=0; expires=Thu, 01 Jan 1970 00:00:00 -0000</param>
                <attack/>
                <evidence>request_method=; path=/; max-age=0; expires=Thu, 01 Jan 1970 00:00:00 -0000</evidence>
                <otherinfo/>
                <solution>Ensure that the HttpOnly flag is set for all cookies.
        </solution>
                <reference>www.owasp.org/index.php/HttpOnly
        </reference>
                <wascid>13</wascid>
            </alertitem>
            <alertitem>
                <pluginid>10010</pluginid>
                <alert>Cookie set without HttpOnly flag</alert>
                <riskcode>1</riskcode>
                <confidence>2</confidence>
                <riskdesc>Low (Medium)</riskdesc>
                <desc>A cookie has been set without the HttpOnly flag, which means that the cookie can be accessed by JavaScript. If a malicious script can be run on this page then the cookie will be accessible and can be transmitted to another site. If this is a session cookie then session hijacking may be possible.
        </desc>
                <uri>http://127.0.0.1:30000/topics</uri>
                <param>request_method=POST; path=/</param>
                <attack/>
                <evidence>request_method=POST; path=/</evidence>
                <otherinfo/>
                <solution>Ensure that the HttpOnly flag is set for all cookies.
        </solution>
                <reference>www.owasp.org/index.php/HttpOnly
        </reference>
                <wascid>13</wascid>
            </alertitem>
            <alertitem>
                <pluginid>10010</pluginid>
                <alert>Cookie set without HttpOnly flag</alert>
                <riskcode>1</riskcode>
                <confidence>2</confidence>
                <riskdesc>Low (Medium)</riskdesc>
                <desc>A cookie has been set without the HttpOnly flag, which means that the cookie can be accessed by JavaScript. If a malicious script can be run on this page then the cookie will be accessible and can be transmitted to another site. If this is a session cookie then session hijacking may be possible.
        </desc>
                <uri>http://127.0.0.1:30000/topics/3</uri>
                <param>request_method=; path=/; max-age=0; expires=Thu, 01 Jan 1970 00:00:00 -0000</param>
                <attack/>
                <evidence>request_method=; path=/; max-age=0; expires=Thu, 01 Jan 1970 00:00:00 -0000</evidence>
                <otherinfo/>
                <solution>Ensure that the HttpOnly flag is set for all cookies.
        </solution>
                <reference>www.owasp.org/index.php/HttpOnly
        </reference>
                <wascid>13</wascid>
            </alertitem>
            <alertitem>
                <pluginid>40012</pluginid>
                <alert>Cross Site Scripting (Reflected)</alert>
                <riskcode>3</riskcode>
                <confidence>2</confidence>
                <riskdesc>High (Medium)</riskdesc>
                <desc>Cross-site Scripting (XSS) is an attack technique that involves echoing attacker-supplied code into a user's browser instance. A browser instance can be a standard web browser client, or a browser object embedded in a software product such as the browser within WinAmp, an RSS reader, or an email client. The code itself is usually written in HTML/JavaScript, but may also extend to VBScript, ActiveX, Java, Flash, or any other browser-supported technology.
        When an attacker gets a user's browser to execute his/her code, the code will run within the security context (or zone) of the hosting web site. With this level of privilege, the code has the ability to read, modify and transmit any sensitive data accessible by the browser. A Cross-site Scripted user could have his/her account hijacked (cookie theft), their browser redirected to another location, or possibly shown fraudulent content delivered by the web site they are visiting. Cross-site Scripting attacks essentially compromise the trust relationship between a user and the web site. Applications utilizing browser object instances which load content from the file system may execute code under the local machine zone allowing for system compromise.

        There are three types of Cross-site Scripting attacks: non-persistent, persistent and DOM-based.
        Non-persistent attacks and DOM-based attacks require a user to either visit a specially crafted link laced with malicious code, or visit a malicious web page containing a web form, which when posted to the vulnerable site, will mount the attack. Using a malicious form will oftentimes take place when the vulnerable resource only accepts HTTP POST requests. In such a case, the form can be submitted automatically, without the victim's knowledge (e.g. by using JavaScript). Upon clicking on the malicious link or submitting the malicious form, the XSS payload will get echoed back and will get interpreted by the user's browser and execute. Another technique to send almost arbitrary requests (GET and POST) is by using an embedded client, such as Adobe Flash.
        Persistent attacks occur when the malicious code is submitted to a web site where it's stored for a period of time. Examples of an attacker's favorite targets often include message board posts, web mail messages, and web chat software. The unsuspecting user is not required to interact with any additional site/link (e.g. an attacker site or a malicious link sent via email), just simply view the web page containing the code.
        </desc>
                <uri>http://127.0.0.1:30000/messages</uri>
                <param>message%5Bcontent%5D</param>
                <attack>&lt;/p&gt;&lt;script&gt;alert(1);&lt;/script&gt;&lt;p&gt;</attack>
                <evidence>&lt;/p&gt;&lt;script&gt;alert(1);&lt;/script&gt;&lt;p&gt;</evidence>
                <otherinfo/>
                <solution>Phase: Architecture and Design
        Use a vetted library or framework that does not allow this weakness to occur or provides constructs that make this weakness easier to avoid.
        Examples of libraries and frameworks that make it easier to generate properly encoded output include Microsoft's Anti-XSS library, the OWASP ESAPI Encoding module, and Apache Wicket.

        Phases: Implementation; Architecture and Design
        Understand the context in which your data will be used and the encoding that will be expected. This is especially important when transmitting data between different components, or when generating outputs that can contain multiple encodings at the same time, such as web pages or multi-part mail messages. Study all expected communication protocols and data representations to determine the required encoding strategies.
        For any data that will be output to another web page, especially any data that was received from external inputs, use the appropriate encoding on all non-alphanumeric characters.
        Consult the XSS Prevention Cheat Sheet for more details on the types of encoding and escaping that are needed.

        Phase: Architecture and Design
        For any security checks that are performed on the client side, ensure that these checks are duplicated on the server side, in order to avoid CWE-602. Attackers can bypass the client-side checks by modifying values after the checks have been performed, or by changing the client to remove the client-side checks entirely. Then, these modified values would be submitted to the server.

        If available, use structured mechanisms that automatically enforce the separation between data and code. These mechanisms may be able to provide the relevant quoting, encoding, and validation automatically, instead of relying on the developer to provide this capability at every point where output is generated.

        Phase: Implementation
        For every web page that is generated, use and specify a character encoding such as ISO-8859-1 or UTF-8. When an encoding is not specified, the web browser may choose a different encoding by guessing which encoding is actually being used by the web page. This can cause the web browser to treat certain sequences as special, opening up the client to subtle XSS attacks. See CWE-116 for more mitigations related to encoding/escaping.

        To help mitigate XSS attacks against the user's session cookie, set the session cookie to be HttpOnly. In browsers that support the HttpOnly feature (such as more recent versions of Internet Explorer and Firefox), this attribute can prevent the user's session cookie from being accessible to malicious client-side scripts that use document.cookie. This is not a complete solution, since HttpOnly is not supported by all browsers. More importantly, XMLHTTPRequest and other powerful browser technologies provide read access to HTTP headers, including the Set-Cookie header in which the HttpOnly flag is set.

        Assume all input is malicious. Use an "accept known good" input validation strategy, i.e., use a whitelist of acceptable inputs that strictly conform to specifications. Reject any input that does not strictly conform to specifications, or transform it into something that does. Do not rely exclusively on looking for malicious or malformed inputs (i.e., do not rely on a blacklist). However, blacklists can be useful for detecting potential attacks or determining which inputs are so malformed that they should be rejected outright.

        When performing input validation, consider all potentially relevant properties, including length, type of input, the full range of acceptable values, missing or extra inputs, syntax, consistency across related fields, and conformance to business rules. As an example of business rule logic, "boat" may be syntactically valid because it only contains alphanumeric characters, but it is not valid if you are expecting colors such as "red" or "blue."

        Ensure that you perform input validation at well-defined interfaces within the application. This will help protect the application even if a component is reused or moved elsewhere.
        </solution>
                <reference>http://projects.webappsec.org/Cross-Site-Scripting
        http://cwe.mitre.org/data/definitions/79.html
        </reference>
                <cweid>79</cweid>
                <wascid>8</wascid>
            </alertitem>
            <alertitem>
                <pluginid>40012</pluginid>
                <alert>Cross Site Scripting (Reflected)</alert>
                <riskcode>3</riskcode>
                <confidence>2</confidence>
                <riskdesc>High (Medium)</riskdesc>
                <desc>Cross-site Scripting (XSS) is an attack technique that involves echoing attacker-supplied code into a user's browser instance. A browser instance can be a standard web browser client, or a browser object embedded in a software product such as the browser within WinAmp, an RSS reader, or an email client. The code itself is usually written in HTML/JavaScript, but may also extend to VBScript, ActiveX, Java, Flash, or any other browser-supported technology.
        When an attacker gets a user's browser to execute his/her code, the code will run within the security context (or zone) of the hosting web site. With this level of privilege, the code has the ability to read, modify and transmit any sensitive data accessible by the browser. A Cross-site Scripted user could have his/her account hijacked (cookie theft), their browser redirected to another location, or possibly shown fraudulent content delivered by the web site they are visiting. Cross-site Scripting attacks essentially compromise the trust relationship between a user and the web site. Applications utilizing browser object instances which load content from the file system may execute code under the local machine zone allowing for system compromise.

        There are three types of Cross-site Scripting attacks: non-persistent, persistent and DOM-based.
        Non-persistent attacks and DOM-based attacks require a user to either visit a specially crafted link laced with malicious code, or visit a malicious web page containing a web form, which when posted to the vulnerable site, will mount the attack. Using a malicious form will oftentimes take place when the vulnerable resource only accepts HTTP POST requests. In such a case, the form can be submitted automatically, without the victim's knowledge (e.g. by using JavaScript). Upon clicking on the malicious link or submitting the malicious form, the XSS payload will get echoed back and will get interpreted by the user's browser and execute. Another technique to send almost arbitrary requests (GET and POST) is by using an embedded client, such as Adobe Flash.
        Persistent attacks occur when the malicious code is submitted to a web site where it's stored for a period of time. Examples of an attacker's favorite targets often include message board posts, web mail messages, and web chat software. The unsuspecting user is not required to interact with any additional site/link (e.g. an attacker site or a malicious link sent via email), just simply view the web page containing the code.
        </desc>
                <uri>http://127.0.0.1:30000/search/index?q=%3C%2Fsmall%3E%3Cscript%3Ealert%281%29%3B%3C%2Fscript%3E%3Csmall%3E</uri>
                <param>q</param>
                <attack>&lt;/small&gt;&lt;script&gt;alert(1);&lt;/script&gt;&lt;small&gt;</attack>
                <evidence>&lt;/small&gt;&lt;script&gt;alert(1);&lt;/script&gt;&lt;small&gt;</evidence>
                <otherinfo/>
                <solution>Phase: Architecture and Design
        Use a vetted library or framework that does not allow this weakness to occur or provides constructs that make this weakness easier to avoid.
        Examples of libraries and frameworks that make it easier to generate properly encoded output include Microsoft's Anti-XSS library, the OWASP ESAPI Encoding module, and Apache Wicket.

        Phases: Implementation; Architecture and Design
        Understand the context in which your data will be used and the encoding that will be expected. This is especially important when transmitting data between different components, or when generating outputs that can contain multiple encodings at the same time, such as web pages or multi-part mail messages. Study all expected communication protocols and data representations to determine the required encoding strategies.
        For any data that will be output to another web page, especially any data that was received from external inputs, use the appropriate encoding on all non-alphanumeric characters.
        Consult the XSS Prevention Cheat Sheet for more details on the types of encoding and escaping that are needed.

        Phase: Architecture and Design
        For any security checks that are performed on the client side, ensure that these checks are duplicated on the server side, in order to avoid CWE-602. Attackers can bypass the client-side checks by modifying values after the checks have been performed, or by changing the client to remove the client-side checks entirely. Then, these modified values would be submitted to the server.

        If available, use structured mechanisms that automatically enforce the separation between data and code. These mechanisms may be able to provide the relevant quoting, encoding, and validation automatically, instead of relying on the developer to provide this capability at every point where output is generated.

        Phase: Implementation
        For every web page that is generated, use and specify a character encoding such as ISO-8859-1 or UTF-8. When an encoding is not specified, the web browser may choose a different encoding by guessing which encoding is actually being used by the web page. This can cause the web browser to treat certain sequences as special, opening up the client to subtle XSS attacks. See CWE-116 for more mitigations related to encoding/escaping.

        To help mitigate XSS attacks against the user's session cookie, set the session cookie to be HttpOnly. In browsers that support the HttpOnly feature (such as more recent versions of Internet Explorer and Firefox), this attribute can prevent the user's session cookie from being accessible to malicious client-side scripts that use document.cookie. This is not a complete solution, since HttpOnly is not supported by all browsers. More importantly, XMLHTTPRequest and other powerful browser technologies provide read access to HTTP headers, including the Set-Cookie header in which the HttpOnly flag is set.

        Assume all input is malicious. Use an "accept known good" input validation strategy, i.e., use a whitelist of acceptable inputs that strictly conform to specifications. Reject any input that does not strictly conform to specifications, or transform it into something that does. Do not rely exclusively on looking for malicious or malformed inputs (i.e., do not rely on a blacklist). However, blacklists can be useful for detecting potential attacks or determining which inputs are so malformed that they should be rejected outright.

        When performing input validation, consider all potentially relevant properties, including length, type of input, the full range of acceptable values, missing or extra inputs, syntax, consistency across related fields, and conformance to business rules. As an example of business rule logic, "boat" may be syntactically valid because it only contains alphanumeric characters, but it is not valid if you are expecting colors such as "red" or "blue."

        Ensure that you perform input validation at well-defined interfaces within the application. This will help protect the application even if a component is reused or moved elsewhere.
        </solution>
                <reference>http://projects.webappsec.org/Cross-Site-Scripting
        http://cwe.mitre.org/data/definitions/79.html
        </reference>
                <cweid>79</cweid>
                <wascid>8</wascid>
            </alertitem>
            <alertitem>
                <pluginid>40018</pluginid>
                <alert>SQL Injection - PostgreSQL</alert>
                <riskcode>3</riskcode>
                <confidence>2</confidence>
                <riskdesc>High (Medium)</riskdesc>
                <desc>SQL injection may be possible.
        </desc>
                <uri>http://127.0.0.1:30000/users?q=user@example.com</uri>
                <param>q</param>
                <attack>user@example.com') UNION ALL select NULL -- </attack>
                <evidence>each UNION query must have the same number of columns</evidence>
                <otherinfo>RDBMS [PostgreSQL] likely, given UNION-specific error message regular expression [\Qeach UNION query must have the same number of columns\E] matched by the HTML results
The vulnerability was detected by manipulating the parameter with an SQL UNION clause to cause a database error message to be returned and recognised</otherinfo>
                <solution>Do not trust client side input, even if there is client side validation in place.  
        In general, type check all data on the server side.
        If the application uses JDBC, use PreparedStatement or CallableStatement, with parameters passed by '?'
        If the application uses ASP, use ADO Command Objects with strong type checking and parameterized queries.
        If database Stored Procedures can be used, use them.
        Do *not* concatenate strings into queries in the stored procedure, or use 'exec', 'exec immediate', or equivalent functionality!
        Do not create dynamic SQL queries using simple string concatenation.
        Escape all data received from the client.
        Apply a 'whitelist' of allowed characters, or a 'blacklist' of disallowed characters in user input.
        Apply the privilege of least privilege by using the least privileged database user possible.
        In particular, avoid using the 'sa' or 'db-owner' database users. This does not eliminate SQL injection, but minimizes its impact.
        Grant the minimum database access that is necessary for the application.
        </solution>
                <otherinfo>RDBMS [PostgreSQL] likely, given UNION-specific error message regular expression [\Qeach UNION query must have the same number of columns\E] matched by the HTML results
        The vulnerability was detected by manipulating the parameter with an SQL UNION clause to cause a database error message to be returned and recognised
        </otherinfo>
                <reference>https://www.owasp.org/index.php/Top_10_2010-A1
        https://www.owasp.org/index.php/SQL_Injection_Prevention_Cheat_Sheet
        </reference>
                <cweid>89</cweid>
                <wascid>19</wascid>
            </alertitem>
            <alertitem>
                <pluginid>40014</pluginid>
                <alert>Cross Site Scripting (Persistent)</alert>
                <riskcode>3</riskcode>
                <confidence>2</confidence>
                <riskdesc>High (Medium)</riskdesc>
                <desc>Cross-site Scripting (XSS) is an attack technique that involves echoing attacker-supplied code into a user's browser instance. A browser instance can be a standard web browser client, or a browser object embedded in a software product such as the browser within WinAmp, an RSS reader, or an email client. The code itself is usually written in HTML/JavaScript, but may also extend to VBScript, ActiveX, Java, Flash, or any other browser-supported technology.
        When an attacker gets a user's browser to execute his/her code, the code will run within the security context (or zone) of the hosting web site. With this level of privilege, the code has the ability to read, modify and transmit any sensitive data accessible by the browser. A Cross-site Scripted user could have his/her account hijacked (cookie theft), their browser redirected to another location, or possibly shown fraudulent content delivered by the web site they are visiting. Cross-site Scripting attacks essentially compromise the trust relationship between a user and the web site. Applications utilizing browser object instances which load content from the file system may execute code under the local machine zone allowing for system compromise.

        There are three types of Cross-site Scripting attacks: non-persistent, persistent and DOM-based.
        Non-persistent attacks and DOM-based attacks require a user to either visit a specially crafted link laced with malicious code, or visit a malicious web page containing a web form, which when posted to the vulnerable site, will mount the attack. Using a malicious form will oftentimes take place when the vulnerable resource only accepts HTTP POST requests. In such a case, the form can be submitted automatically, without the victim's knowledge (e.g. by using JavaScript). Upon clicking on the malicious link or submitting the malicious form, the XSS payload will get echoed back and will get interpreted by the user's browser and execute. Another technique to send almost arbitrary requests (GET and POST) is by using an embedded client, such as Adobe Flash.
        Persistent attacks occur when the malicious code is submitted to a web site where it's stored for a period of time. Examples of an attacker's favorite targets often include message board posts, web mail messages, and web chat software. The unsuspecting user is not required to interact with any additional site/link (e.g. an attacker site or a malicious link sent via email), just simply view the web page containing the code.
        </desc>
                <uri>http://127.0.0.1:30000/topics/1</uri>
                <param>message%5Bcontent%5D</param>
                <attack>&lt;/div&gt;&lt;script&gt;alert(1);&lt;/script&gt;&lt;div&gt;</attack>
                <otherinfo>Source URL: http://127.0.0.1:30000/messages</otherinfo>
                <solution>Phase: Architecture and Design
        Use a vetted library or framework that does not allow this weakness to occur or provides constructs that make this weakness easier to avoid.
        Examples of libraries and frameworks that make it easier to generate properly encoded output include Microsoft's Anti-XSS library, the OWASP ESAPI Encoding module, and Apache Wicket.

        Phases: Implementation; Architecture and Design
        Understand the context in which your data will be used and the encoding that will be expected. This is especially important when transmitting data between different components, or when generating outputs that can contain multiple encodings at the same time, such as web pages or multi-part mail messages. Study all expected communication protocols and data representations to determine the required encoding strategies.
        For any data that will be output to another web page, especially any data that was received from external inputs, use the appropriate encoding on all non-alphanumeric characters.
        Consult the XSS Prevention Cheat Sheet for more details on the types of encoding and escaping that are needed.

        Phase: Architecture and Design
        For any security checks that are performed on the client side, ensure that these checks are duplicated on the server side, in order to avoid CWE-602. Attackers can bypass the client-side checks by modifying values after the checks have been performed, or by changing the client to remove the client-side checks entirely. Then, these modified values would be submitted to the server.

        If available, use structured mechanisms that automatically enforce the separation between data and code. These mechanisms may be able to provide the relevant quoting, encoding, and validation automatically, instead of relying on the developer to provide this capability at every point where output is generated.

        Phase: Implementation
        For every web page that is generated, use and specify a character encoding such as ISO-8859-1 or UTF-8. When an encoding is not specified, the web browser may choose a different encoding by guessing which encoding is actually being used by the web page. This can cause the web browser to treat certain sequences as special, opening up the client to subtle XSS attacks. See CWE-116 for more mitigations related to encoding/escaping.

        To help mitigate XSS attacks against the user's session cookie, set the session cookie to be HttpOnly. In browsers that support the HttpOnly feature (such as more recent versions of Internet Explorer and Firefox), this attribute can prevent the user's session cookie from being accessible to malicious client-side scripts that use document.cookie. This is not a complete solution, since HttpOnly is not supported by all browsers. More importantly, XMLHTTPRequest and other powerful browser technologies provide read access to HTTP headers, including the Set-Cookie header in which the HttpOnly flag is set.

        Assume all input is malicious. Use an "accept known good" input validation strategy, i.e., use a whitelist of acceptable inputs that strictly conform to specifications. Reject any input that does not strictly conform to specifications, or transform it into something that does. Do not rely exclusively on looking for malicious or malformed inputs (i.e., do not rely on a blacklist). However, blacklists can be useful for detecting potential attacks or determining which inputs are so malformed that they should be rejected outright.

        When performing input validation, consider all potentially relevant properties, including length, type of input, the full range of acceptable values, missing or extra inputs, syntax, consistency across related fields, and conformance to business rules. As an example of business rule logic, "boat" may be syntactically valid because it only contains alphanumeric characters, but it is not valid if you are expecting colors such as "red" or "blue."

        Ensure that you perform input validation at well-defined interfaces within the application. This will help protect the application even if a component is reused or moved elsewhere.
        </solution>
                <otherinfo>Source URL: http://127.0.0.1:30000/messages
        </otherinfo>
                <reference>http://projects.webappsec.org/Cross-Site-Scripting
        http://cwe.mitre.org/data/definitions/79.html
        </reference>
                <cweid>79</cweid>
                <wascid>8</wascid>
            </alertitem>
        </alerts>
    </site>
    <site host="ciscobinary.openh264.org" name="http://ciscobinary.openh264.org" port="80" ssl="false">
        <alerts>
            <alertitem>
                <pluginid>10021</pluginid>
                <alert>X-Content-Type-Options Header Missing</alert>
                <riskcode>1</riskcode>
                <confidence>2</confidence>
                <riskdesc>Low (Medium)</riskdesc>
                <desc>The Anti-MIME-Sniffing header X-Content-Type-Options was not set to 'nosniff'. This allows older versions of Internet Explorer and Chrome to perform MIME-sniffing on the response body, potentially causing the response body to be interpreted and displayed as a content type other than the declared content type. Current (early 2014) and legacy versions of Firefox will use the declared content type (if one is set), rather than performing MIME-sniffing.
        </desc>
                <uri>http://ciscobinary.openh264.org/openh264-linux64-4adf9cd6dd1358eefe3cbb5eddbfbf4ff06cfa65.zip</uri>
                <param/>
                <attack/>
                <otherinfo>This issue still applies to error type pages (401, 403, 500, etc) as those pages are often still affected by injection issues, in which case there is still concern for browsers sniffing pages away from their actual content type.</otherinfo>
                <solution>Ensure that the application/web server sets the Content-Type header appropriately, and that it sets the X-Content-Type-Options header to 'nosniff' for all web pages.
        If possible, ensure that the end user uses a standards-compliant and modern web browser that does not perform MIME-sniffing at all, or that can be directed by the web application/web server to not perform MIME-sniffing.
        </solution>
                <otherinfo>This issue still applies to error type pages (401, 403, 500, etc) as those pages are often still affected by injection issues, in which case there is still concern for browsers sniffing pages away from their actual content type.
        </otherinfo>
                <reference>http://msdn.microsoft.com/en-us/library/ie/gg622941%28v=vs.85%29.aspx
        https://www.owasp.org/index.php/List_of_useful_HTTP_headers
        </reference>
                <wascid>15</wascid>
            </alertitem>
        </alerts>
    </site>
    <site host="ocsp.digicert.com" name="http://ocsp.digicert.com" port="80" ssl="false">
        <alerts>
            <alertitem>
                <pluginid>10021</pluginid>
                <alert>X-Content-Type-Options Header Missing</alert>
                <riskcode>1</riskcode>
                <confidence>2</confidence>
                <riskdesc>Low (Medium)</riskdesc>
                <desc>The Anti-MIME-Sniffing header X-Content-Type-Options was not set to 'nosniff'. This allows older versions of Internet Explorer and Chrome to perform MIME-sniffing on the response body, potentially causing the response body to be interpreted and displayed as a content type other than the declared content type. Current (early 2014) and legacy versions of Firefox will use the declared content type (if one is set), rather than performing MIME-sniffing.
        </desc>
                <uri>http://ocsp.digicert.com/</uri>
                <param/>
                <attack/>
                <otherinfo>This issue still applies to error type pages (401, 403, 500, etc) as those pages are often still affected by injection issues, in which case there is still concern for browsers sniffing pages away from their actual content type.</otherinfo>
                <solution>Ensure that the application/web server sets the Content-Type header appropriately, and that it sets the X-Content-Type-Options header to 'nosniff' for all web pages.
        If possible, ensure that the end user uses a standards-compliant and modern web browser that does not perform MIME-sniffing at all, or that can be directed by the web application/web server to not perform MIME-sniffing.
        </solution>
                <otherinfo>This issue still applies to error type pages (401, 403, 500, etc) as those pages are often still affected by injection issues, in which case there is still concern for browsers sniffing pages away from their actual content type.
        </otherinfo>
                <reference>http://msdn.microsoft.com/en-us/library/ie/gg622941%28v=vs.85%29.aspx
        https://www.owasp.org/index.php/List_of_useful_HTTP_headers
        </reference>
                <wascid>15</wascid>
            </alertitem>
        </alerts>
    </site>
</OWASPZAPReport>


```
