# 🌩️ Cloudflare Log Analysis Dashboard — Splunk

A hands-on project where I built a Splunk dashboard using **Cloudflare HTTP request logs** to analyze web traffic, WAF events, geolocation data, and overall site activity.

I used a standalone Cloudflare JSON log file for this lab, but the same dashboard setup can easily support **real-time Cloudflare log streaming** in a live environment.

---

## 🎯 Objective

To design and build an interactive Splunk dashboard that highlights:

- Total and successful HTTP requests  
- WAF challenges and blocks  
- Server-side error trends  
- URI access patterns  
- Top client IPs  
- Global traffic distribution  

---

## 🧩 Lab Setup

- **Platform:** Splunk Enterprise  
- **Log Source:** Cloudflare HTTP request logs [`cloudflare_http_requests_full_*.json`](https://drive.google.com/drive/folders/16n7PakUL8WfShuNrgtqvopyJQc4ByLjf?usp=sharing)
- **Source Type:** `_json`  
- **Important Fields:** `ClientIP`, `URI`, `Status`, `WAFAction`  

---

## 🕒 Task 0 — Time Range Input

A universal time-range input was added for all dashboard panels:

- Add **Time** input  
- Label → `Time Range`  
- Token → `time_range`  
- Add **Submit** button  
- Apply `time_range` token to every search panel

---

## 📊 Task 1 — Web Activity Summary

### 🔹 Total Requests
```
index="cloudflare_sample_haxcamp" 
| stats count AS "Total Requests"
```

### 🔹 Successful Responses (200)
```
index="cloudflare_sample_haxcamp" 
| stats count AS "200 Responses"
```

### 🔹 WAF Challenges
```
index="cloudflare_sample_haxcamp" WAFAction=challenge
| stats count AS "WAF Challenges"
```

### 🔹 WAF Blocks
```
index="cloudflare_sample_haxcamp" WAFAction=block
| stats count AS "WAF Blocks"
```

### 🔹 Server Errors (5xx)
```
index="cloudflare_sample_haxcamp"
| where status >= 500 AND status <= 599
| stats count AS "Server Errors"
```

---

## 📈 Task 2 — Web Statistics

### 🔹 Top Requested URIs
```
index="cloudflare_sample_haxcamp"
| stats count AS Hits BY URI
| sort -Hits
| head 10
```

### 🔹 Top Users by IP Address
```
index="cloudflare_sample_haxcamp"
| stats count AS Hits BY OriginIP
| sort -Hits
| head 10
```

---

## 🌍 Task 3 — Geo Mapping (Client IP Traffic)

### 🔹 Choropleth Map Search
```
index="cloudflare_sample_haxcamp"
| table ClientIP
| iplocation ClientIP
| stats count BY Country
| geom geo_countries featureIdField="Country"
```

---

## 🖼 Screenshots

(Add your screenshots here)

![Dashboard Overview](<img width="1920" height="1020" alt="Screenshot 2025-11-23 133708" src="https://github.com/user-attachments/assets/2cf16b14-43f0-4e17-b4be-8acf7587bc09" />
)

![Geo Traffic Map](<img width="1920" height="1020" alt="Screenshot 2025-11-23 135158" src="https://github.com/user-attachments/assets/16dbcb92-3cfb-40c5-a3cb-393b56cd2ff1" />
)

---

## 🏁 Conclusion

This dashboard project helped me:

- Analyze Cloudflare logs in Splunk  
- Track traffic, WAF actions, and server responses  
- Visualize access patterns and client distribution  
- Build a clean SOC-style dashboard  
- Improve my **SIEM**, **log analysis**, and **monitoring** skills  

---

## 🔖 Tags

`#Cloudflare` `#Splunk` `#SIEM` `#WAF`  
`#Dashboard` `#CyberSecurity` `#LogAnalysis`  
`#BlueTeam` `#DetectionEngineering` `#HandsOnLearning`
