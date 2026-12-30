# Host Header Injection Testing

### Practical Web Application Security Testing Using Burp Suite

## Project Overview

This project focuses on understanding and testing Host Header Injection and related HTTP request vulnerabilities through practical exercises on PortSwigger Web Security Academy.

The objective was to explore how manipulating HTTP headers and sending ambiguous HTTP requests can affect web application functionality, authentication mechanisms and caching behaviour.

The practical testing was performed using Burp Suite, mainly its Proxy and Repeater tools, to intercept, inspect, modify and analyse HTTP requests and server responses.

## Objectives

- Understand the role of the HTTP Host header in web applications.
- Learn how Host header manipulation can introduce security risks.
- Practise capturing and analysing HTTP requests using Burp Suite.
- Modify HTTP requests and examine server responses using Repeater.
- Understand password reset poisoning, authentication bypass and web cache poisoning.
- Identify potential security impacts and recommend appropriate preventive measures.

## Practical Labs Covered

### 1. Password Reset Poisoning Using Host Header Injection

**Objective:** Understand how manipulating the Host header can affect password reset functionality.

**Activities performed:**
- Examined password reset requests using Burp Proxy.
- Intercepted and modified HTTP requests.
- Used Burp Repeater to analyse server responses.
- Examined how a manipulated Host header could affect password reset links.

**Security impact:** Potential exposure of password reset tokens and unauthorised account access.

### 2. Host Header Authentication Bypass

**Objective:** Understand how Host header manipulation can affect access to restricted administrative functionality.

**Activities performed:**
- Examined HTTP requests and responses.
- Modified Host header values using Burp Repeater.
- Tested the application's response to alternative Host values.
- Analysed access to the administrative interface.

**Security impact:** Potential unauthorised access to restricted administrative functionality.

### 3. Web Cache Poisoning via Ambiguous Requests

**Objective:** Understand how inconsistent interpretation of HTTP requests can affect caching behaviour.

**Activities performed:**
- Examined HTTP caching-related response headers.
- Analysed duplicate and ambiguous Host header handling.
- Modified requests using Burp Repeater.
- Observed cache-related behaviour and responses.

**Security impact:** Potential delivery of manipulated content through a shared web cache.

## Tools and Technologies

- Burp Suite Community Edition
- Burp Proxy
- Burp Repeater
- PortSwigger Web Security Academy
- HTTP/1.1
- Web Browser
- PortSwigger Exploit Server

## Skills Practised

- HTTP request and response analysis
- Host header manipulation
- Manual web application security testing
- Burp Suite Proxy and Repeater
- Password reset security testing
- Authentication and access-control testing
- HTTP caching behaviour analysis
- Vulnerability impact assessment
- Security mitigation and prevention concepts

## Key Learning Outcomes

Through these exercises, I gained practical experience in intercepting and modifying HTTP requests, analysing server responses and understanding how improper HTTP request handling can introduce security weaknesses.

I also developed a better understanding of the importance of secure password reset mechanisms, proper authentication and authorisation controls, Host header validation and consistent request handling between caching systems and backend servers.

## Security Recommendations

- Use a trusted, fixed domain when generating password reset links.
- Validate incoming Host headers and reject unexpected values.
- Implement proper server-side authentication and authorisation.
- Avoid relying on Host header values for access-control decisions.
- Reject duplicate or conflicting HTTP Host headers.
- Maintain consistent request parsing between reverse proxies, caches and backend servers.

## Testing Environment

All practical exercises were performed in authorised PortSwigger Web Security Academy lab environments for educational purposes.

The project was conducted as a controlled learning exercise and did not involve testing unauthorised real-world applications.

## Project Report

The complete internship project report contains practical testing steps, screenshots, observations, vulnerability analysis, potential impacts and recommended mitigations.


## Author

**Tisha Rathod**

Cybersecurity | Web Application Security | Beginner Security Researcher
