# OverTheWire Natas – Level 3 → Level 4

## 1. Objective

The objective of this level was to investigate how websites communicate instructions to search engine crawlers and understand how information exposed through these instructions can reveal resources that are not directly linked on a webpage.

## 2. Reconnaissance

I started by examining the website and investigating its publicly accessible resources.

One of the first files I checked was:

```text
/robots.txt
```

I used the following command in Kali Linux:

```bash
curl "$TARGET/robots.txt"
```

The file returned the following content:

```text
User-agent: *
Disallow: /s3cr3t/
```

## 3. Analysis and Discovery

I analysed the robots.txt file and identified two important directives:

- `User-agent: *` – Applies the instruction to all web crawlers.
- `Disallow: /s3cr3t/` – Requests that crawlers do not access the specified directory.

This revealed the existence of a directory that was not immediately visible through the website's normal navigation.

I understood that robots.txt is not an access-control mechanism. It provides crawler instructions but does not prevent ordinary users from requesting the listed resources.

## 4. Investigation

Based on this discovery, I investigated the directory directly through the browser rather than relying only on links available on the homepage.

This demonstrated how examining publicly accessible website configuration files can help identify additional resources during web reconnaissance.

## 5. Tools Used

- Kali Linux
- cURL
- Web Browser
- Browser Developer Tools

## 6. Key Concepts Learned

1. **Web Crawlers:** Automated programs used by search engines to discover and process website content.
2. **robots.txt:** A file that provides crawling instructions to search engine bots.
3. **Directory Enumeration:** The process of discovering website directories and resources.
4. **Information Disclosure:** Information unintentionally exposed by a website that could assist further investigation.
5. **HTTP Requests:** Understanding how to request website resources directly.

## 7. Security Takeaway

Sensitive directories should never rely on robots.txt for protection.

If a resource contains confidential information, proper authentication and authorization controls must be implemented on the server.

A directory being excluded from search engine crawling does not make its contents private.

## 8. Conclusion

This exercise improved my understanding of web reconnaissance and how seemingly harmless configuration files can expose useful information about a website's structure.

I learned to investigate resources systematically rather than relying solely on what is displayed on a webpage.
