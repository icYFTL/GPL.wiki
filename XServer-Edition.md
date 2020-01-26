# XServer Edition 
## Created specially for server deploying.

**For good deploy we need:**
1. Nginx/Apache (I prefer use Nginx)
2. Python3

_Gunicorn/Supervisor (Manually)_

***

Add to nginx config record that `"yoursite.com/gpl"` redirects to `"localhost:7865"` _(you may change port)_;

After that use `nohup python3 GPL.py &` comma to up GPL.

That is the easiest manual for `GPL XServer Edition` deploying.