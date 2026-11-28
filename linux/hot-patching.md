# Kĩ thuật hot-patching

### Dùng OWASP Coraza WAF
* Nginx conf
  ```
  # NGINX Coraza Module
  load_module modules/ngx_http_coraza_module.so;
  
  http {
      coraza_rules_file /etc/coraza/coraza.conf;
      coraza_rules_file /etc/coraza/crs-setup.conf;
      coraza_rules_file /etc/coraza/rules/*.conf;
  
      server {
          listen 80;
          location / {
              coraza_enable on;
              proxy_pass http://backend;
          }
      }
  }
  ```
