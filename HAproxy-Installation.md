					Install HAProxy 

Create 3 virtual machine VM_1 ,VM_2,Haproxy


Install Apache2 on  VM_1 & VM_2
Go inside VM_1 & VM_2 machine 
vim /var/www/html/index.html
add follow code 


`> <!DOCTYPE html>`
`> <html>`
`> <body>`
`> <h1>Sever 1</h1>`
`> </body>`
`> </html>`


do it same for VM_2  sever 2 instead of server 1
start apache2 on both machine 


create HAProxy
change super user
   	* apt-get update
install haproxy
   	* apt-get install haproxy -y
Enable haproxy
 	* goto vim /etc/defau;t/haproxy 
        * change Enable 0 as 1
Added server file to haproxt.cfg
	* goto vim /etc/haproxy/haproxy.cfg
	* add below line
	 	**frontend haproxy_in**
			**bind *:80**
			**default_backend haproxy_http**
		**backend haproxy_http**
			**balance roundrobin**
			**mode http**
			**Server VM_1 <IP:PORT> check**
			**Server VM_2 <IP:PORT> check**
            save it !
Start haproxy
          * service haproxy reload

now ping all 3 ip 
go to browser check haproxy IP vice versa it display server 1 and server 2 
