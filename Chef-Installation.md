

cd /opt
wget https://packages.chef.io/stable/el/7/chefdk-0.16.28-l.el7.X86_64.rpm
rpm -Uvh chefdk-0.16.28-1.el7.X86-64.rpm
yum install wget
mkdir chef -ws
vi myrecipe.rb
package 'httpd' do
action:install
end
service 'httpd' do
action :start
end


chef-apply myrecipe.rb
service httpd status
cd chef-ws
mkdir chef-training
cd chef-training
mkdir .chef
cd .chef

**go to chef web browser and Adminstration tab and click on the organisation,
 on the left hand side you will get an option "Generate Knife Config". You will get
a Knife.rb file open that file and copy content save this content in file name

knife.rb in workstation.

then in the chef UI go to "Reset Validation key" and copy the content

organisation name-validator.pem
(in this case saved as devops-validator.pem) 

click on the user(here babu)and click on "Reset Key file" and copy and paste it in workstation 
as user.pem file(babu.pem file in the directory /opt/chef-ws/chef-training/.chef
) 


[root@ip-172-31-60-152 recipes]# cat default.rb
package 'httpd' do
action :install
end
service 'httpd' do
action :start
end
template '/var/www/html/index.html' do
source 'index.html.erb'
end

[root@ip-172-31-60-152 recipes]# pwd
/opt/chef-ws/chef-training/cookbooks/apache/recipes


 vi index.html.erb

<html>
<h1>This is chef Testing- Narendra </h1>
<h2><%= node[:fqdn] %></h2>
</html>


[root@ip-172-31-60-152 default]# pwd
/opt/chef-ws/chef-training/cookbooks/apache/templates/default


****You should be in a directory where .chef file is present in order 
to run a knife command.(inside .chef there will be knife.rb file)


[root@ip-172-31-60-152 chef-training]# ls -la
total 4
drwxr-xr-x. 4 root root   53 Jul 29 12:14 .
drwxr-xr-x. 3 root root   82 Jul 29 11:10 ..
-r--------. 1 root root 1671 Jul 29 12:14 awslinux.pem
drwxr-xr-x. 4 root root  101 Oct 16 20:20 .chef
drwxr-xr-x. 3 root root   19 Jul 29 11:16 cookbooks

knife cookbook upload apache




*********Chef-server installation:*********

cd /opt
yum install wget -y
wget https://packages.chef.io/stable/el/7/chef-server-core-12.8.0-1.el7X86_64.rpm
rpm -Uvh chef-server-core-12.8.0-1.el7.X86_64.rpm
chef-server-ctl reconfigure
chef-server-ctl user-create babu F.N(Narendra) L.N(Kalyanam) mail(narendra21221@gmail.com) password(narendra16) --filename /opt/devops-validator.pem

chef-server-ctl install chef-manage
chef-server-ctl reconfigure
chef-manage-ctl reconfigure
chef-server-ctl install opscode-push-jobs-server

Open ports HTTP&HTTPS in AWS

Paste public IP in browser you should be able to see the Dashboard of chef-server in web page.




********chef-client*******

search for .pem file for awslinux.pem 
open the file, Copy the content and in the workstation to awslinux.pem

chmod 400 awslinux.pem


copy the ip of client and in the workstation,

 knife bootstrap 172.31.63.170 -i awslinux.pem -x ec2-user --run-list 'recipe[apache]' --sudo -N chef-client3





---AWS OPSWORKS (aws opsworks register --infrastructure-class ec2 --region 
us-east-1 --stack-id 6e631c7c-de21-416b-ac5e-fa6cc9905531 --ssh-username [username] 
--ssh-private-key [key-path] i-087fbad18525223ef)