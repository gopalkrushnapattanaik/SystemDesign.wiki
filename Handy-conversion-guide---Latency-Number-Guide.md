Handy conversion guide:
* 2.5 million seconds per month
* 1 request per second = 2.5 million requests per month
* 40 requests per second = 100 million requests per month
* 400 requests per second = 1 billion requests per month


Read To Write Ratio.

For example assume We have R/W Ratio is 100:1 
* 400 write Requests/Second & 400*100 ~ 40,000 Read requests.
* if each write requests in bounds 1KB of data 
     * Then in a month 1KB * 400 req/Sec * 2.5 million seconds ~ 1KB*1Billion ~ 1 TB /month (in 5 years 60TB data inflow assuming these are all new contents and not update on existing content)
* Coming to Read Requests 
     * 40,000 Read Requests/Second ~= 40K*2.5M ~= 100 billion Read Requests/month.


Conclusions:
Once we have all data about our Traffic requirement numbers ... then carry out Load Tests and check how much load each server can take to perform optimally and scale the entire system accordingly.
