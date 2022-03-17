```shell
[00:00:00] Build started
[00:00:00] git clone -q --branch=main https://github.com/hemanth22/python-restapi.git /home/appveyor/projects/python-restapi
[00:00:01] git checkout -qf 427fe8021ed8497717ccdc6b795764f1c8bb036a
[00:00:01] Running "test_script" scripts
[00:00:01] ls -ltrh
[00:00:01] total 88K
[00:00:01] -rw-r--r-- 1 appveyor appveyor 396 Mar 17 04:41 temperatureHelper.xml
[00:00:01] -rw-r--r-- 1 appveyor appveyor 371 Mar 17 04:41 subHelper.xml
[00:00:01] -rw-r--r-- 1 appveyor appveyor 968 Mar 17 04:41 restapitest3.py
[00:00:01] -rw-r--r-- 1 appveyor appveyor 790 Mar 17 04:41 restapitest2.py
[00:00:01] -rw-r--r-- 1 appveyor appveyor 599 Mar 17 04:41 restapitest.py
[00:00:01] -rw-r--r-- 1 appveyor appveyor   9 Mar 17 04:41 requirements.txt
[00:00:01] -rw-r--r-- 1 appveyor appveyor 283 Mar 17 04:41 noteHelper.xml
[00:00:01] -rw-r--r-- 1 appveyor appveyor 434 Mar 17 04:41 findtag.py
[00:00:01] -rw-r--r-- 1 appveyor appveyor 753 Mar 17 04:41 findrresult.py
[00:00:01] -rw-r--r-- 1 appveyor appveyor 368 Mar 17 04:41 calc.xml
[00:00:01] -rw-r--r-- 1 appveyor appveyor 244 Mar 17 04:41 appveyor.yml
[00:00:01] -rw-r--r-- 1 appveyor appveyor 353 Mar 17 04:41 addHelper.xml
[00:00:01] -rw-r--r-- 1 appveyor appveyor  38 Mar 17 04:41 README.md
[00:00:01] -rw-r--r-- 1 appveyor appveyor 34K Mar 17 04:41 LICENSE
[00:00:01] sudo apt-get update
[00:00:02] 
[00:00:02] 0% [Working]
[00:00:02]             
[00:00:02] Hit:1 http://us.archive.ubuntu.com/ubuntu bionic InRelease
[00:00:02] 
[00:00:02] 0% [Connecting to packages.microsoft.com] [Connected to download.docker.com (99.84.167.43)] [Connecting to download.virtualbox.org] [Connected to repo.mongodb.org (13.249.87.37)] [Connecting to ppa.launchpad.net (91.189.95.85)] [Connecting
[00:00:02] 0% [1 InRelease gpgv 242 kB] [Waiting for headers] [Connecting to packages.microsoft.com (13.90.21.104)] [Connected to download.docker.com (99.84.167.43)] [Waiting for headers] [Connected to repo.mongodb.org (13.249.87.37)] [Connecting to 
[00:00:02]                                                                                                                                                                                                                                                
[00:00:02] Get:2 http://us.archive.ubuntu.com/ubuntu bionic-updates InRelease [88.7 kB]
[00:00:02] 
[00:00:02] 0% [1 InRelease gpgv 242 kB] [2 InRelease 14.2 kB/88.7 kB 16%] [Connecting to packages.microsoft.com (13.90.21.104)] [Connected to download.docker.com (99.84.167.43)] [Waiting for headers] [Connected to repo.mongodb.org (13.249.87.37)] [Co
[00:00:02]                                                                                                                                                                                                                                                
[00:00:02] Get:3 https://dl.yarnpkg.com/debian stable InRelease [17.1 kB]
[00:00:02] 
[00:00:02] 0% [1 InRelease gpgv 242 kB] [2 InRelease 15.6 kB/88.7 kB 18%] [Connected to packages.microsoft.com (13.90.21.104)] [Connected to download.docker.com (99.84.167.43)] [Waiting for headers] [Waiting for headers] [Connecting to ppa.launchpad.
[00:00:02]                                                                                                                                                                                                                                                
[00:00:02] Hit:4 http://download.virtualbox.org/virtualbox/debian bionic InRelease
[00:00:02] 
[00:00:02] 0% [1 InRelease gpgv 242 kB] [2 InRelease 15.6 kB/88.7 kB 18%] [Connected to packages.microsoft.com (13.90.21.104)] [Connected to download.docker.com (99.84.167.43)] [Waiting for headers] [Connecting to ppa.launchpad.net (91.189.95.85)] [C
[00:00:02] 0% [1 InRelease gpgv 242 kB] [2 InRelease 38.8 kB/88.7 kB 44%] [Connected to packages.microsoft.com (13.90.21.104)] [Waiting for headers] [Waiting for headers] [Waiting for headers] [Connected to packagecloud.io (52.52.85.114)] [Connected 
[00:00:02]                                                                                                                                                                                                                                                
[00:00:02] Get:6 https://download.docker.com/linux/ubuntu bionic InRelease [64.4 kB]
[00:00:02] 
[00:00:02] 0% [1 InRelease gpgv 242 kB] [2 InRelease 38.8 kB/88.7 kB 44%] [Connected to packages.microsoft.com (13.90.21.104)] [6 InRelease 32.3 kB/64.4 kB 50%] [Waiting for headers] [Waiting for headers] [Connected to packagecloud.io (52.52.85.114)]
[00:00:02] 0% [1 InRelease gpgv 242 kB] [2 InRelease 46.0 kB/88.7 kB 52%] [Connected to packages.microsoft.com (13.90.21.104)] [Waiting for headers] [Waiting for headers] [Connected to packagecloud.io (52.52.85.114)] [Connected to dl.google.com (142.
[00:00:02]                                                                                                                                                                                                                                                
[00:00:02] Ign:7 https://repo.mongodb.org/apt/ubuntu bionic/mongodb-org/5.0 InRelease
[00:00:02] 
[00:00:02] 0% [1 InRelease gpgv 242 kB] [2 InRelease 80.8 kB/88.7 kB 91%] [Connecting to apt.llvm.org] [Connected to packages.microsoft.com (13.90.21.104)] [Waiting for headers] [Connected to packagecloud.io (52.52.85.114)] [Waiting for headers] [Wai
[00:00:02]                                                                                                                                                                                                                                                
[00:00:02] 0% [1 InRelease gpgv 242 kB] [Waiting for headers] [Connecting to apt.llvm.org] [Waiting for headers] [Waiting for headers] [Waiting for headers] [Connected to packagecloud.io (52.52.85.114)] [Waiting for headers] [Waiting for headers]
[00:00:02]                                                                                                                                                                                                                                            
[00:00:02] Get:8 https://packages.microsoft.com/ubuntu/18.04/prod bionic InRelease [4003 B]
[00:00:02] 
[00:00:02] 0% [Connecting to download.mono-project.com (72.21.81.200)] [1 InRelease gpgv 242 kB] [Waiting for headers] [Connecting to apt.llvm.org] [Waiting for headers] [Waiting for headers] [Waiting for headers] [Connected to packagecloud.io (52.52
[00:00:02]                                                                                                                                                                                                                                                
[00:00:02] Get:9 https://dl.google.com/linux/chrome/deb stable InRelease [1811 B]
[00:00:02] 
[00:00:02] 0% [Connecting to download.mono-project.com (72.21.81.200)] [1 InRelease gpgv 242 kB] [Waiting for headers] [Connecting to apt.llvm.org] [Waiting for headers] [Waiting for headers] [Waiting for headers] [Connected to packagecloud.io (52.52
[00:00:02] 0% [Connecting to download.mono-project.com (72.21.81.200)] [1 InRelease gpgv 242 kB] [Waiting for headers] [Connecting to apt.llvm.org] [Waiting for headers] [Waiting for headers] [Waiting for headers] [Connected to packagecloud.io (52.52
[00:00:02]                                                                                                                                                                                                                                                
[00:00:02] Get:10 http://us.archive.ubuntu.com/ubuntu bionic-backports InRelease [74.6 kB]
[00:00:02] 
[00:00:02] 0% [Connecting to download.mono-project.com (72.21.81.200)] [1 InRelease gpgv 242 kB] [10 InRelease 2602 B/74.6 kB 3%] [Connecting to apt.llvm.org] [Waiting for headers] [Waiting for headers] [Waiting for headers] [Connected to packageclou
[00:00:02]                                                                                                                                                                                                                                                
[00:00:02] Get:11 http://ppa.launchpad.net/rabbitmq/rabbitmq-erlang/ubuntu bionic InRelease [15.9 kB]
[00:00:02] 
[00:00:02] 0% [Connected to download.mono-project.com (72.21.81.200)] [1 InRelease gpgv 242 kB] [10 InRelease 25.8 kB/74.6 kB 35%] [Connecting to apt.llvm.org] [Waiting for headers] [Waiting for headers] [11 InRelease 2572 B/15.9 kB 16%] [Connected t
[00:00:02]                                                                                                                                                                                                                                                
[00:00:02] Hit:12 https://packages.microsoft.com/ubuntu/18.04/mssql-server-2019 bionic InRelease
[00:00:02] 
[00:00:02] 0% [Connected to download.mono-project.com (72.21.81.200)] [1 InRelease gpgv 242 kB] [10 InRelease 37.4 kB/74.6 kB 50%] [Connecting to apt.llvm.org] [Waiting for headers] [11 InRelease 2572 B/15.9 kB 16%] [Connected to packagecloud.io (52.
[00:00:02]                                                                                                                                                                                                                                                
[00:00:02] Get:13 https://repo.mongodb.org/apt/ubuntu bionic/mongodb-org/5.0 Release [5391 B]
[00:00:02] 
[00:00:02] 0% [Connected to download.mono-project.com (72.21.81.200)] [1 InRelease gpgv 242 kB] [10 InRelease 57.6 kB/74.6 kB 77%] [Connecting to apt.llvm.org] [Waiting for headers] [11 InRelease 5468 B/15.9 kB 34%] [Connected to packagecloud.io (52.
[00:00:02]                                                                                                                                                                                                                                                
[00:00:02] Get:14 https://packages.cloud.google.com/apt cloud-sdk InRelease [6745 B]
[00:00:02] 
[00:00:02] 0% [Connected to download.mono-project.com (72.21.81.200)] [1 InRelease gpgv 242 kB] [10 InRelease 63.4 kB/74.6 kB 85%] [Connecting to apt.llvm.org] [Waiting for headers] [11 InRelease 5468 B/15.9 kB 34%] [Connected to packagecloud.io (52.
[00:00:02] 0% [Connected to download.mono-project.com (72.21.81.200)] [1 InRelease gpgv 242 kB] [10 InRelease 74.6 kB/74.6 kB 100%] [Connecting to apt.llvm.org] [Waiting for headers] [Waiting for headers] [11 InRelease 5468 B/15.9 kB 34%] [Connected 
[00:00:02] 0% [Connected to download.mono-project.com (72.21.81.200)] [1 InRelease gpgv 242 kB] [Waiting for headers] [Connecting to apt.llvm.org] [Waiting for headers] [Waiting for headers] [11 InRelease 5468 B/15.9 kB 34%] [Connected to packageclou
[00:00:02]                                                                                                                                                                                                                                                
[00:00:02] Hit:15 https://packages.microsoft.com/repos/azure-cli bionic InRelease
[00:00:02] 
[00:00:02] 0% [Connected to download.mono-project.com (72.21.81.200)] [1 InRelease gpgv 242 kB] [Waiting for headers] [Connecting to apt.llvm.org] [Connecting to apt.postgresql.org] [Waiting for headers] [11 InRelease 11.3 kB/15.9 kB 71%] [Connected 
[00:00:02] 0% [Connected to download.mono-project.com (72.21.81.200)] [Waiting for headers] [Connecting to apt.llvm.org] [Connecting to apt.postgresql.org] [Waiting for headers] [11 InRelease 14.2 kB/15.9 kB 89%] [Connected to packagecloud.io (52.52.
[00:00:02] 0% [Connected to download.mono-project.com (72.21.81.200)] [3 InRelease gpgv 17.1 kB] [Waiting for headers] [Connecting to apt.llvm.org] [Connecting to apt.postgresql.org (147.75.85.69)] [Waiting for headers] [11 InRelease 14.2 kB/15.9 kB 
[00:00:02]                                                                                                                                                                                                                                                
[00:00:02] Get:16 http://us.archive.ubuntu.com/ubuntu bionic-security InRelease [88.7 kB]
[00:00:02] 
[00:00:02] 0% [Connected to download.mono-project.com (72.21.81.200)] [3 InRelease gpgv 17.1 kB] [16 InRelease 2602 B/88.7 kB 3%] [Connecting to apt.llvm.org] [Connecting to apt.postgresql.org (147.75.85.69)] [Waiting for headers] [11 InRelease 14.2 
[00:00:02]                                                                                                                                                                                                                                                
[00:00:02] 0% [Waiting for headers] [3 InRelease gpgv 17.1 kB] [Connecting to apt.llvm.org] [Connecting to apt.postgresql.org (147.75.85.69)] [Waiting for headers] [11 InRelease 14.2 kB/15.9 kB 89%] [Waiting for headers]
[00:00:02]                                                                                                                                                                                                                  
[00:00:02] Get:17 https://repo.mongodb.org/apt/ubuntu bionic/mongodb-org/5.0 Release.gpg [801 B]
[00:00:02] 
[00:00:02] 0% [Waiting for headers] [3 InRelease gpgv 17.1 kB] [Connecting to apt.llvm.org] [Connecting to apt.postgresql.org (147.75.85.69)] [17 Release.gpg 801 B/801 B 100%] [11 InRelease 14.2 kB/15.9 kB 89%] [Waiting for headers]
[00:00:02]                                                                                                                                                                                                                              
[00:00:02] 0% [Waiting for headers] [3 InRelease gpgv 17.1 kB] [Connecting to apt.llvm.org] [Connecting to apt.postgresql.org (147.75.85.69)] [11 InRelease 14.2 kB/15.9 kB 89%] [Waiting for headers]
[00:00:02]                                                                                                                                                                                            
[00:00:02] Hit:5 https://download.mono-project.com/repo/ubuntu stable-bionic InRelease
[00:00:02] 
[00:00:02]                                                                                                                                                                                            
[00:00:02] 0% [3 InRelease gpgv 17.1 kB] [Connecting to apt.llvm.org] [Connecting to apt.postgresql.org (147.75.85.69)] [11 InRelease 14.2 kB/15.9 kB 89%] [Waiting for headers]
[00:00:02]                                                                                                                                                                      
[00:00:02] 0% [3 InRelease gpgv 17.1 kB] [Connecting to apt.llvm.org] [Connecting to apt.postgresql.org (147.75.85.69)] [Waiting for headers]
[00:00:02] 0% [Connecting to apt.llvm.org] [Connecting to apt.postgresql.org (147.75.85.69)] [Connecting to ppa.launchpad.net (91.189.95.85)] [Waiting for headers]
[00:00:02] 0% [4 InRelease gpgv 4432 B] [Connecting to apt.llvm.org] [Connecting to apt.postgresql.org (147.75.85.69)] [Connecting to ppa.launchpad.net (91.189.95.85)] [Waiting for headers] [Waiting for headers]
[00:00:02]                                                                                                                                                                                                         
[00:00:02] 0% [4 InRelease gpgv 4432 B] [Connecting to apt.llvm.org] [Waiting for headers] [Connecting to ppa.launchpad.net (91.189.95.85)] [Connecting to packagecloud.io (52.52.85.114)] [Waiting for headers]
[00:00:02]                                                                                                                                                                                                      
[00:00:02] Get:19 https://dl.yarnpkg.com/debian stable/main all Packages [10.6 kB]
[00:00:02] 
[00:00:02] 0% [4 InRelease gpgv 4432 B] [Connecting to apt.llvm.org (199.232.198.49)] [Waiting for headers] [Connecting to ppa.launchpad.net (91.189.95.85)] [Connecting to packagecloud.io (52.52.85.114)] [19 Packages 0 B/10.6 kB 0%]
[00:00:02]                                                                                                                                                                                                                              
[00:00:02] 0% [4 InRelease gpgv 4432 B] [Connecting to apt.llvm.org (199.232.198.49)] [Waiting for headers] [Connecting to ppa.launchpad.net (91.189.95.85)] [Connecting to packagecloud.io (52.52.85.114)]
[00:00:02] 0% [19 Packages store 0 B] [4 InRelease gpgv 4432 B] [Connecting to apt.llvm.org (199.232.198.49)] [Waiting for headers] [Connecting to ppa.launchpad.net (91.189.95.85)] [Connecting to packagecloud.io (52.52.85.114)] [Waiting for headers]
[00:00:02]                                                                                                                                                                                                                                               
[00:00:02] 0% [4 InRelease gpgv 4432 B] [Connecting to apt.llvm.org (199.232.198.49)] [Waiting for headers] [Connecting to ppa.launchpad.net (91.189.95.85)] [Connecting to packagecloud.io (52.52.85.114)] [Waiting for headers]
[00:00:02]                                                                                                                                                                                                                       
[00:00:02] Get:20 https://dl.yarnpkg.com/debian stable/main i386 Packages [10.6 kB]
[00:00:02] 
[00:00:02]                                                                                                                                                                                                                       
[00:00:02] 0% [4 InRelease gpgv 4432 B] [Waiting for headers] [Waiting for headers] [Connecting to ppa.launchpad.net (91.189.95.85)] [Connecting to packagecloud.io (52.52.85.114)] [Waiting for headers]
[00:00:02] 0% [20 Packages store 0 B] [Connecting to d28dx6y1hfq314.cloudfront.net] [4 InRelease gpgv 4432 B] [Waiting for headers] [Waiting for headers] [Waiting for headers] [Connecting to packagecloud.io (52.52.85.114)] [Waiting for headers]
[00:00:02]                                                                                                                                                                                                                                          
[00:00:02] 0% [Connecting to d28dx6y1hfq314.cloudfront.net] [4 InRelease gpgv 4432 B] [Waiting for headers] [Waiting for headers] [Waiting for headers] [Connecting to packagecloud.io (52.52.85.114)] [Waiting for headers]
[00:00:02]                                                                                                                                                                                                                  
[00:00:02] Get:21 https://dl.yarnpkg.com/debian stable/main amd64 Packages [10.6 kB]
[00:00:02] 
[00:00:02]                                                                                                                                                                                                                  
[00:00:02] 0% [Connecting to d28dx6y1hfq314.cloudfront.net] [4 InRelease gpgv 4432 B] [Waiting for headers] [Waiting for headers] [Waiting for headers] [Connecting to packagecloud.io (52.52.85.114)]
[00:00:02] 0% [21 Packages store 0 B] [Connecting to d28dx6y1hfq314.cloudfront.net] [4 InRelease gpgv 4432 B] [Waiting for headers] [Waiting for headers] [Waiting for headers] [Connected to packagecloud.io (52.52.85.114)]
[00:00:02] 0% [21 Packages store 72.7 kB] [Connecting to d28dx6y1hfq314.cloudfront.net] [4 InRelease gpgv 4432 B] [Connecting to apt.llvm.org (199.232.198.49)] [Waiting for headers] [Waiting for headers] [Connected to packagecloud.io (52.52.85.114)]
[00:00:02]                                                                                                                                                                                                                                               
[00:00:02] 0% [Connecting to d28dx6y1hfq314.cloudfront.net] [4 InRelease gpgv 4432 B] [Waiting for headers] [Waiting for headers] [Waiting for headers] [Connected to packagecloud.io (52.52.85.114)]
[00:00:02] 0% [Connecting to d28dx6y1hfq314.cloudfront.net] [4 InRelease gpgv 4432 B] [Connecting to apt.llvm.org (199.232.198.49)] [Waiting for headers] [Waiting for headers] [Connected to packagecloud.io (52.52.85.114)]
[00:00:02]                                                                                                                                                                                                                   
[00:00:02] Get:24 http://apt.postgresql.org/pub/repos/apt bionic-pgdg InRelease [110 kB]
[00:00:02] 
[00:00:02] 0% [Connected to d28dx6y1hfq314.cloudfront.net (13.249.90.70)] [4 InRelease gpgv 4432 B] [Waiting for headers] [24 InRelease 14.2 kB/110 kB 13%] [Waiting for headers] [Connected to packagecloud.io (52.52.85.114)]
[00:00:02]                                                                                                                                                                                                                     
[00:00:02] 0% [Connected to d28dx6y1hfq314.cloudfront.net (13.249.90.70)] [4 InRelease gpgv 4432 B] [24 InRelease 14.2 kB/110 kB 13%] [Waiting for headers] [Connected to packagecloud.io (52.52.85.114)]
[00:00:02]                                                                                                                                                                                               
[00:00:02] 0% [Connected to d28dx6y1hfq314.cloudfront.net (13.249.90.70)] [24 InRelease 14.2 kB/110 kB 13%] [Waiting for headers] [Connected to packagecloud.io (52.52.85.114)]
[00:00:02] 0% [Connected to d28dx6y1hfq314.cloudfront.net (13.249.90.70)] [6 InRelease gpgv 64.4 kB] [24 InRelease 14.2 kB/110 kB 13%] [Waiting for headers] [Connected to packagecloud.io (52.52.85.114)]
[00:00:02]                                                                                                                                                                                                
[00:00:02] Get:26 http://ppa.launchpad.net/ubuntu-mozilla-security/ppa/ubuntu bionic InRelease [15.4 kB]
[00:00:02] 
[00:00:02] 0% [Connecting to apt.llvm.org (199.232.198.49)] [Waiting for headers] [6 InRelease gpgv 64.4 kB] [24 InRelease 14.2 kB/110 kB 13%] [26 InRelease 2572 B/15.4 kB 17%] [Connected to packagecloud.io (52.52.85.114)]
[00:00:02] 0% [Connected to apt.llvm.org (199.232.198.49)] [Waiting for headers] [6 InRelease gpgv 64.4 kB] [24 InRelease 14.2 kB/110 kB 13%] [Connecting to ppa.launchpad.net (91.189.95.85)] [Connected to packagecloud.io (52.52.85.114)]
[00:00:02]                                                                                                                                                                                                                                  
[00:00:02] Hit:22 https://apt.llvm.org/bionic llvm-toolchain-bionic-9 InRelease
[00:00:02] 
[00:00:02]                                                                                                                                                                                                                                  
[00:00:02] 0% [Waiting for headers] [6 InRelease gpgv 64.4 kB] [24 InRelease 14.2 kB/110 kB 13%] [Connecting to ppa.launchpad.net (91.189.95.85)] [Connected to packagecloud.io (52.52.85.114)]
[00:00:02]                                                                                                                                                                                     
[00:00:02] Hit:23 https://apt.llvm.org/bionic llvm-toolchain-bionic-10 InRelease
[00:00:02] 
[00:00:02] 0% [Waiting for headers] [Waiting for headers] [6 InRelease gpgv 64.4 kB] [24 InRelease 14.2 kB/110 kB 13%] [Connecting to ppa.launchpad.net (91.189.95.85)] [Connected to packagecloud.io (52.52.85.114)]
[00:00:02]                                                                                                                                                                                                           
[00:00:02] Hit:25 https://apt.llvm.org/bionic llvm-toolchain-bionic-11 InRelease
[00:00:02] 
[00:00:02]                                                                                                                                                                                                           
[00:00:02] 0% [Waiting for headers] [6 InRelease gpgv 64.4 kB] [24 InRelease 43.2 kB/110 kB 39%] [Connecting to ppa.launchpad.net (91.189.95.85)] [Waiting for headers]
[00:00:02]                                                                                                                                                             
[00:00:02] 0% [Waiting for headers] [24 InRelease 43.2 kB/110 kB 39%] [Connecting to ppa.launchpad.net (91.189.95.85)] [Waiting for headers]
[00:00:02] 0% [Waiting for headers] [2 InRelease gpgv 88.7 kB] [Waiting for headers] [24 InRelease 43.2 kB/110 kB 39%] [Connecting to ppa.launchpad.net (91.189.95.85)] [Waiting for headers]
[00:00:02]                                                                                                                                                                                   
[00:00:02] Get:27 https://download.docker.com/linux/ubuntu bionic/stable amd64 Packages [23.7 kB]
[00:00:02] 
[00:00:02] 0% [Waiting for headers] [2 InRelease gpgv 88.7 kB] [27 Packages 8192 B/23.7 kB 35%] [24 InRelease 43.2 kB/110 kB 39%] [Connecting to ppa.launchpad.net (91.189.95.85)] [Waiting for headers]
[00:00:02]                                                                                                                                                                                              
[00:00:02] 0% [Waiting for headers] [2 InRelease gpgv 88.7 kB] [24 InRelease 43.2 kB/110 kB 39%] [Connecting to ppa.launchpad.net (91.189.95.85)] [Waiting for headers]
[00:00:02] 0% [27 Packages store 0 B] [Waiting for headers] [2 InRelease gpgv 88.7 kB] [24 InRelease 43.2 kB/110 kB 39%] [Connecting to ppa.launchpad.net (91.189.95.85)] [Waiting for headers]
[00:00:02]                                                                                                                                                                                     
[00:00:02] 0% [Waiting for headers] [2 InRelease gpgv 88.7 kB] [24 InRelease 43.2 kB/110 kB 39%] [Connecting to ppa.launchpad.net (91.189.95.85)] [Waiting for headers]
[00:00:02]                                                                                                                                                             
[00:00:02] 0% [Waiting for headers] [2 InRelease gpgv 88.7 kB] [24 InRelease 43.2 kB/110 kB 39%] [Waiting for headers]
[00:00:02]                                                                                                            
[00:00:02] 0% [Waiting for headers] [24 InRelease 101 kB/110 kB 92%] [Waiting for headers]
[00:00:02] 0% [Waiting for headers] [8 InRelease gpgv 4003 B] [24 InRelease 101 kB/110 kB 92%] [Waiting for headers]
[00:00:02]                                                                                                          
[00:00:02] Hit:29 http://ppa.launchpad.net/git-core/ppa/ubuntu bionic InRelease
[00:00:02] 
[00:00:02] 0% [Waiting for headers] [8 InRelease gpgv 4003 B] [Waiting for headers] [24 InRelease 101 kB/110 kB 92%] [Connecting to ppa.launchpad.net (91.189.95.85)]
[00:00:02]                                                                                                                                                           
[00:00:02] Get:30 http://us.archive.ubuntu.com/ubuntu bionic-updates/main i386 Packages [1434 kB]
[00:00:02] 
[00:00:02] 0% [Waiting for headers] [8 InRelease gpgv 4003 B] [30 Packages 4133 B/1434 kB 0%] [24 InRelease 101 kB/110 kB 92%] [Connecting to ppa.launchpad.net (91.189.95.85)]
[00:00:02]                                                                                                                                                                     
[00:00:02] Hit:18 https://packagecloud.io/rabbitmq/rabbitmq-server/ubuntu bionic InRelease
[00:00:02] 
[00:00:02]                                                                                                                                                                     
[00:00:02] 0% [8 InRelease gpgv 4003 B] [30 Packages 82.3 kB/1434 kB 6%] [24 InRelease 101 kB/110 kB 92%] [Connecting to ppa.launchpad.net (91.189.95.85)]
[00:00:02]                                                                                                                                                
[00:00:02] 0% [Waiting for headers] [8 InRelease gpgv 4003 B] [30 Packages 191 kB/1434 kB 13%] [Connecting to ppa.launchpad.net (91.189.95.85)]
[00:00:02]                                                                                                                                     
[00:00:02] 0% [Waiting for headers] [30 Packages 273 kB/1434 kB 19%] [Connecting to ppa.launchpad.net (91.189.95.85)]
[00:00:02] 0% [Waiting for headers] [9 InRelease gpgv 1811 B] [30 Packages 273 kB/1434 kB 19%] [Waiting for headers] [Connecting to ppa.launchpad.net (91.189.95.85)]
[00:00:02]                                                                                                                                                           
[00:00:02] Get:31 https://packages.microsoft.com/ubuntu/18.04/prod bionic/main amd64 Packages [244 kB]
[00:00:02] 
[00:00:02]                                                                                                                                                           
[00:00:02] 0% [Waiting for headers] [9 InRelease gpgv 1811 B] [30 Packages 924 kB/1434 kB 64%] [31 Packages 32.4 kB/244 kB 13%] [Waiting for headers]
[00:00:02]                                                                                                                                           
[00:00:02] Hit:28 https://packagecloud.io/github/git-lfs/ubuntu bionic InRelease
[00:00:02] 
[00:00:02]                                                                                                                                           
[00:00:02] 0% [9 InRelease gpgv 1811 B] [30 Packages 1320 kB/1434 kB 92%] [31 Packages 32.4 kB/244 kB 13%] [Waiting for headers]
[00:00:02]                                                                                                                      
[00:00:02] 0% [9 InRelease gpgv 1811 B] [31 Packages 32.4 kB/244 kB 13%] [Waiting for headers]
[00:00:02] 0% [30 Packages store 0 B] [9 InRelease gpgv 1811 B] [Waiting for headers] [31 Packages 97.9 kB/244 kB 40%] [Waiting for headers]
[00:00:02]                                                                                                                                  
[00:00:02] Get:32 http://us.archive.ubuntu.com/ubuntu bionic-updates/main amd64 Packages [2464 kB]
[00:00:02] 
[00:00:02] 0% [30 Packages store 0 B] [9 InRelease gpgv 1811 B] [32 Packages 16.4 kB/2464 kB 1%] [31 Packages 213 kB/244 kB 87%] [Waiting for headers]
[00:00:02]                                                                                                                                            
[00:00:02] Hit:33 http://ppa.launchpad.net/openjdk-r/ppa/ubuntu bionic InRelease
[00:00:02] 
[00:00:02] 0% [30 Packages store 0 B] [9 InRelease gpgv 1811 B] [32 Packages 737 kB/2464 kB 30%] [31 Packages 213 kB/244 kB 87%] [Connecting to ppa.launchpad.net (91.189.95.85)]
[00:00:02]                                                                                                                                                                       
[00:00:03] 0% [30 Packages store 0 B] [9 InRelease gpgv 1811 B] [32 Packages 745 kB/2464 kB 30%] [Connecting to ppa.launchpad.net (91.189.95.85)]
[00:00:03]                                                                                                                                       
[00:00:03] 0% [30 Packages store 0 B] [9 InRelease gpgv 1811 B] [Waiting for headers] [Connecting to ppa.launchpad.net (91.189.95.85)]
[00:00:03]                                                                                                                            
[00:00:03] Get:34 http://us.archive.ubuntu.com/ubuntu bionic-updates/main Translation-en [465 kB]
[00:00:03] 
[00:00:03] 0% [30 Packages store 0 B] [9 InRelease gpgv 1811 B] [34 Translation-en 0 B/465 kB 0%] [Connecting to ppa.launchpad.net (91.189.95.85)]
[00:00:03]                                                                                                                                        
[00:00:03] 0% [30 Packages store 0 B] [9 InRelease gpgv 1811 B] [Connecting to ppa.launchpad.net (91.189.95.85)]
[00:00:03]                                                                                                      
[00:00:03] Get:35 http://us.archive.ubuntu.com/ubuntu bionic-updates/restricted amd64 Packages [671 kB]
[00:00:03] 
[00:00:03] 0% [30 Packages store 0 B] [9 InRelease gpgv 1811 B] [35 Packages 4096 B/671 kB 1%] [Connecting to ppa.launchpad.net (91.189.95.85)]
[00:00:03]                                                                                                                                     
[00:00:03] 0% [30 Packages store 0 B] [9 InRelease gpgv 1811 B] [Waiting for headers] [Connecting to ppa.launchpad.net (91.189.95.85)]
[00:00:03]                                                                                                                            
[00:00:03] Get:36 http://us.archive.ubuntu.com/ubuntu bionic-updates/restricted Translation-en [92.1 kB]
[00:00:03] 
[00:00:03] 0% [30 Packages store 0 B] [9 InRelease gpgv 1811 B] [36 Translation-en 20.7 kB/92.1 kB 23%] [Connecting to ppa.launchpad.net (91.189.95.85)]
[00:00:03]                                                                                                                                              
[00:00:03] 0% [30 Packages store 0 B] [9 InRelease gpgv 1811 B] [Connecting to ppa.launchpad.net (91.189.95.85)]
[00:00:03]                                                                                                      
[00:00:03] Get:37 http://us.archive.ubuntu.com/ubuntu bionic-updates/universe i386 Packages [1601 kB]
[00:00:03] 
[00:00:03] 0% [30 Packages store 0 B] [9 InRelease gpgv 1811 B] [37 Packages 53.2 kB/1601 kB 3%] [Connecting to ppa.launchpad.net (91.189.95.85)]
[00:00:03]                                                                                                                                       
[00:00:03] 0% [30 Packages store 0 B] [9 InRelease gpgv 1811 B] [Waiting for headers]
[00:00:03]                                                                           
[00:00:03] Get:38 http://us.archive.ubuntu.com/ubuntu bionic-updates/universe amd64 Packages [1794 kB]
[00:00:03] 
[00:00:03] 0% [30 Packages store 0 B] [9 InRelease gpgv 1811 B] [38 Packages 0 B/1794 kB 0%] [Waiting for headers]
[00:00:03]                                                                                                        
[00:00:03] 0% [30 Packages store 0 B] [9 InRelease gpgv 1811 B] [Waiting for headers]
[00:00:03]                                                                           
[00:00:03] Get:39 http://us.archive.ubuntu.com/ubuntu bionic-updates/universe Translation-en [388 kB]
[00:00:03] 
[00:00:03] 0% [30 Packages store 0 B] [9 InRelease gpgv 1811 B] [39 Translation-en 0 B/388 kB 0%] [Waiting for headers]
[00:00:03]                                                                                                             
[00:00:03] 0% [30 Packages store 0 B] [9 InRelease gpgv 1811 B] [Waiting for headers]
[00:00:03]                                                                           
[00:00:03] 0% [30 Packages store 0 B] [Waiting for headers]
[00:00:03] 0% [30 Packages store 0 B] [12 InRelease gpgv 10.5 kB] [Waiting for headers] [Waiting for headers]
[00:00:03]                                                                                                   
[00:00:03] Hit:40 http://ppa.launchpad.net/ubuntu-toolchain-r/test/ubuntu bionic InRelease
[00:00:03] 
[00:00:03]                                                                                                   
[00:00:03] 0% [30 Packages store 0 B] [12 InRelease gpgv 10.5 kB] [Waiting for headers]
[00:00:03]                                                                             
[00:00:03] Get:41 https://dl.google.com/linux/chrome/deb stable/main amd64 Packages [1090 B]
[00:00:03] 
[00:00:03]                                                                             
[00:00:03] 0% [30 Packages store 0 B] [12 InRelease gpgv 10.5 kB]
[00:00:03]                                                       
[00:00:03] 0% [30 Packages store 0 B]
[00:00:03] 0% [30 Packages store 0 B] [14 InRelease gpgv 6745 B]
[00:00:03]                                                      
[00:00:03] 0% [14 InRelease gpgv 6745 B]
[00:00:03] 0% [31 Packages store 0 B] [14 InRelease gpgv 6745 B]
[00:00:03]                                                      
[00:00:03] 0% [31 Packages store 0 B]
[00:00:03] 0% [31 Packages store 0 B] [10 InRelease gpgv 74.6 kB] [Waiting for headers]
[00:00:03]                                                                             
[00:00:03] 0% [10 InRelease gpgv 74.6 kB] [Waiting for headers]
[00:00:03] 0% [32 Packages store 0 B] [10 InRelease gpgv 74.6 kB] [Waiting for headers]
[00:00:03]                                                                             
[00:00:03] Get:42 https://packages.cloud.google.com/apt cloud-sdk/main amd64 Packages [233 kB]
[00:00:03] 
[00:00:03] 0% [32 Packages store 0 B] [10 InRelease gpgv 74.6 kB] [42 Packages 726 B/233 kB 0%]
[00:00:03]                                                                                     
[00:00:03] 0% [32 Packages store 0 B] [42 Packages 49.2 kB/233 kB 21%]
[00:00:03] 0% [32 Packages store 0 B] [15 InRelease gpgv 3964 B] [42 Packages 53.3 kB/233 kB 23%]
[00:00:03]                                                                                       
[00:00:03] 0% [32 Packages store 0 B] [15 InRelease gpgv 3964 B]
[00:00:03]                                                      
[00:00:03] Get:43 https://packages.cloud.google.com/apt cloud-sdk/main i386 Packages [177 kB]
[00:00:03] 
[00:00:03] 0% [32 Packages store 0 B] [15 InRelease gpgv 3964 B] [43 Packages 3488 B/177 kB 2%]
[00:00:03]                                                                                     
[00:00:03] 0% [32 Packages store 0 B] [43 Packages 145 kB/177 kB 82%]
[00:00:03] 0% [32 Packages store 0 B] [16 InRelease gpgv 88.7 kB] [43 Packages 147 kB/177 kB 83%]
[00:00:03]                                                                                       
[00:00:03] 0% [32 Packages store 0 B] [16 InRelease gpgv 88.7 kB]
[00:00:03]                                                       
[00:00:03] 0% [32 Packages store 0 B]
[00:00:03] 0% [32 Packages store 0 B] [17 Release.gpg gpgv 5391 B] [Waiting for headers]
[00:00:03]                                                                              
[00:00:03] Get:44 http://us.archive.ubuntu.com/ubuntu bionic-security/main amd64 Packages [2118 kB]
[00:00:03] 
[00:00:03] 0% [32 Packages store 0 B] [17 Release.gpg gpgv 5391 B] [44 Packages 262 kB/2118 kB 12%]
[00:00:03]                                                                                         
[00:00:03] 0% [32 Packages store 0 B] [17 Release.gpg gpgv 5391 B]
[00:00:03]                                                        
[00:00:03] Get:45 http://us.archive.ubuntu.com/ubuntu bionic-security/main i386 Packages [1129 kB]
[00:00:03] 
[00:00:03] 0% [32 Packages store 0 B] [17 Release.gpg gpgv 5391 B] [45 Packages 122 kB/1129 kB 11%]
[00:00:03]                                                                                         
[00:00:03] 0% [32 Packages store 0 B] [17 Release.gpg gpgv 5391 B]
[00:00:03]                                                        
[00:00:03] Get:46 http://us.archive.ubuntu.com/ubuntu bionic-security/main Translation-en [373 kB]
[00:00:03] 
[00:00:03] 0% [32 Packages store 0 B] [17 Release.gpg gpgv 5391 B] [46 Translation-en 0 B/373 kB 0%]
[00:00:03]                                                                                          
[00:00:03] 0% [32 Packages store 0 B] [17 Release.gpg gpgv 5391 B]
[00:00:03]                                                        
[00:00:03] Get:47 http://us.archive.ubuntu.com/ubuntu bionic-security/restricted amd64 Packages [646 kB]
[00:00:03] 
[00:00:04] 0% [32 Packages store 0 B] [17 Release.gpg gpgv 5391 B] [47 Packages 0 B/646 kB 0%]
[00:00:04]                                                                                    
[00:00:04] 0% [32 Packages store 0 B] [17 Release.gpg gpgv 5391 B]
[00:00:04]                                                        
[00:00:04] Get:48 http://us.archive.ubuntu.com/ubuntu bionic-security/restricted Translation-en [88.3 kB]
[00:00:04] 
[00:00:04] 0% [32 Packages store 0 B] [17 Release.gpg gpgv 5391 B] [48 Translation-en 0 B/88.3 kB 0%]
[00:00:04]                                                                                           
[00:00:04] 0% [32 Packages store 0 B] [17 Release.gpg gpgv 5391 B]
[00:00:04]                                                        
[00:00:04] Get:49 http://us.archive.ubuntu.com/ubuntu bionic-security/universe amd64 Packages [1179 kB]
[00:00:04] 
[00:00:04] 0% [32 Packages store 0 B] [17 Release.gpg gpgv 5391 B] [49 Packages 0 B/1179 kB 0%]
[00:00:04]                                                                                     
[00:00:04] 0% [32 Packages store 0 B] [17 Release.gpg gpgv 5391 B]
[00:00:04]                                                        
[00:00:04] Get:50 http://us.archive.ubuntu.com/ubuntu bionic-security/universe i386 Packages [1010 kB]
[00:00:04] 
[00:00:04] 0% [32 Packages store 0 B] [17 Release.gpg gpgv 5391 B] [50 Packages 0 B/1010 kB 0%]
[00:00:04]                                                                                     
[00:00:04] 0% [32 Packages store 0 B] [17 Release.gpg gpgv 5391 B]
[00:00:04]                                                        
[00:00:04] Get:51 http://us.archive.ubuntu.com/ubuntu bionic-security/universe Translation-en [271 kB]
[00:00:04] 
[00:00:04] 0% [32 Packages store 0 B] [17 Release.gpg gpgv 5391 B] [51 Translation-en 0 B/271 kB 0%]
[00:00:04]                                                                                          
[00:00:04] 0% [17 Release.gpg gpgv 5391 B] [51 Translation-en 262 kB/271 kB 97%]
[00:00:04] 0% [34 Translation-en store 0 B] [17 Release.gpg gpgv 5391 B] [51 Translation-en 262 kB/271 kB 97%]
[00:00:04]                                                                                                    
[00:00:04] 0% [34 Translation-en store 0 B] [17 Release.gpg gpgv 5391 B]
[00:00:04]                                                              
[00:00:04] 0% [34 Translation-en store 0 B]
[00:00:04] 0% [34 Translation-en store 0 B] [5 InRelease gpgv 5143 B] [Waiting for headers]
[00:00:04]                                                                                 
[00:00:04] Get:52 https://repo.mongodb.org/apt/ubuntu bionic/mongodb-org/5.0/multiverse amd64 Packages [13.0 kB]
[00:00:04] 
[00:00:04] 0% [34 Translation-en store 0 B] [5 InRelease gpgv 5143 B] [52 Packages 0 B/13.0 kB 0%]
[00:00:04]                                                                                        
[00:00:04] 0% [34 Translation-en store 0 B] [5 InRelease gpgv 5143 B]
[00:00:04]                                                           
[00:00:04] 0% [34 Translation-en store 0 B]
[00:00:04] 0% [34 Translation-en store 0 B] [11 InRelease gpgv 15.9 kB]
[00:00:04]                                                             
[00:00:04] 0% [11 InRelease gpgv 15.9 kB]
[00:00:04] 0% [35 Packages store 0 B] [11 InRelease gpgv 15.9 kB]
[00:00:04]                                                       
[00:00:04] 0% [35 Packages store 0 B]
[00:00:04] 0% [35 Packages store 0 B] [26 InRelease gpgv 15.4 kB] [Connecting to ppa.launchpad.net (91.189.95.85)]
[00:00:04]                                                                                                        
[00:00:04] 0% [26 InRelease gpgv 15.4 kB] [Connecting to ppa.launchpad.net (91.189.95.85)]
[00:00:04] 0% [36 Translation-en store 0 B] [26 InRelease gpgv 15.4 kB] [Connecting to ppa.launchpad.net (91.189.95.85)]
[00:00:04]                                                                                                              
[00:00:04] 0% [36 Translation-en store 0 B] [Waiting for headers]
[00:00:04] 0% [36 Translation-en store 0 B] [22 InRelease gpgv 6818 B] [Waiting for headers]
[00:00:04]                                                                                  
[00:00:04] 0% [22 InRelease gpgv 6818 B] [Waiting for headers]
[00:00:04] 0% [37 Packages store 0 B] [22 InRelease gpgv 6818 B] [Waiting for headers]
[00:00:04]                                                                            
[00:00:04] Get:53 http://ppa.launchpad.net/rabbitmq/rabbitmq-erlang/ubuntu bionic/main i386 Packages [3276 B]
[00:00:04] 
[00:00:04] 0% [37 Packages store 0 B] [22 InRelease gpgv 6818 B] [53 Packages 2672 B/3276 B 82%]
[00:00:04]                                                                                      
[00:00:04] 0% [37 Packages store 0 B] [22 InRelease gpgv 6818 B]
[00:00:04] 0% [37 Packages store 0 B] [Connecting to ppa.launchpad.net (91.189.95.85)]
[00:00:04] 0% [37 Packages store 0 B] [23 InRelease gpgv 6822 B] [Connecting to ppa.launchpad.net (91.189.95.85)]
[00:00:04]                                                                                                       
[00:00:04] 0% [37 Packages store 0 B] [Waiting for headers]
[00:00:04] 0% [37 Packages store 0 B] [25 InRelease gpgv 6819 B] [Waiting for headers]
[00:00:04]                                                                            
[00:00:04] Get:54 http://ppa.launchpad.net/rabbitmq/rabbitmq-erlang/ubuntu bionic/main amd64 Packages [8436 B]
[00:00:04] 
[00:00:04] 0% [37 Packages store 0 B] [25 InRelease gpgv 6819 B] [54 Packages 2671 B/8436 B 32%]
[00:00:04] 0% [37 Packages store 0 B] [25 InRelease gpgv 6819 B] [Connecting to ppa.launchpad.net (91.189.95.85)]
[00:00:04]                                                                                                       
[00:00:04] 0% [37 Packages store 0 B] [Connecting to ppa.launchpad.net (91.189.95.85)]
[00:00:04] 0% [37 Packages store 0 B] [29 InRelease gpgv 20.8 kB] [Connecting to ppa.launchpad.net (91.189.95.85)]
[00:00:04]                                                                                                        
[00:00:04] 0% [29 InRelease gpgv 20.8 kB] [Waiting for headers]
[00:00:05] 0% [38 Packages store 0 B] [29 InRelease gpgv 20.8 kB] [Waiting for headers]
[00:00:05]                                                                             
[00:00:05] Get:55 http://ppa.launchpad.net/ubuntu-mozilla-security/ppa/ubuntu bionic/main amd64 Packages [28.6 kB]
[00:00:05] 
[00:00:05] 0% [38 Packages store 0 B] [29 InRelease gpgv 20.8 kB] [55 Packages 2670 B/28.6 kB 9%]
[00:00:05]                                                                                       
[00:00:05] 0% [38 Packages store 0 B] [55 Packages 8462 B/28.6 kB 30%]
[00:00:05] 0% [38 Packages store 0 B] [18 InRelease gpgv 25.0 kB] [55 Packages 8462 B/28.6 kB 30%]
[00:00:05]                                                                                        
[00:00:05] 0% [38 Packages store 0 B] [18 InRelease gpgv 25.0 kB]
[00:00:05]                                                       
[00:00:05] 0% [38 Packages store 0 B]
[00:00:05] 0% [38 Packages store 0 B] [24 InRelease gpgv 110 kB]
[00:00:05]                                                      
[00:00:05] 0% [38 Packages store 0 B]
[00:00:05] 0% [38 Packages store 0 B] [28 InRelease gpgv 24.4 kB] [Waiting for headers]
[00:00:05]                                                                             
[00:00:05] 0% [38 Packages store 0 B] [Waiting for headers]
[00:00:05] 0% [38 Packages store 0 B] [33 InRelease gpgv 20.8 kB] [Waiting for headers]
[00:00:05]                                                                             
[00:00:05] 0% [33 InRelease gpgv 20.8 kB] [Waiting for headers]
[00:00:05] 0% [39 Translation-en store 0 B] [33 InRelease gpgv 20.8 kB] [Waiting for headers]
[00:00:05]                                                                                   
[00:00:05] Get:56 http://apt.postgresql.org/pub/repos/apt bionic-pgdg/main i386 Packages [257 kB]
[00:00:05] 
[00:00:05] 0% [39 Translation-en store 0 B] [33 InRelease gpgv 20.8 kB] [56 Packages 14.2 kB/257 kB 6%]
[00:00:05]                                                                                             
[00:00:05] 0% [39 Translation-en store 0 B] [56 Packages 14.2 kB/257 kB 6%]
[00:00:05] 0% [39 Translation-en store 0 B] [40 InRelease gpgv 20.8 kB] [56 Packages 14.2 kB/257 kB 6%]
[00:00:05]                                                                                             
[00:00:05] 0% [40 InRelease gpgv 20.8 kB] [56 Packages 43.2 kB/257 kB 17%]
[00:00:05] 0% [41 Packages store 0 B] [40 InRelease gpgv 20.8 kB] [56 Packages 43.2 kB/257 kB 17%]
[00:00:05]                                                                                        
[00:00:05] 0% [40 InRelease gpgv 20.8 kB] [56 Packages 43.2 kB/257 kB 17%]
[00:00:05] 0% [42 Packages store 0 B] [40 InRelease gpgv 20.8 kB] [56 Packages 43.2 kB/257 kB 17%]
[00:00:05]                                                                                        
[00:00:05] 0% [40 InRelease gpgv 20.8 kB] [56 Packages 43.2 kB/257 kB 17%]
[00:00:05] 0% [43 Packages store 0 B] [40 InRelease gpgv 20.8 kB] [56 Packages 43.2 kB/257 kB 17%]
[00:00:05]                                                                                        
[00:00:05] 0% [40 InRelease gpgv 20.8 kB] [56 Packages 101 kB/257 kB 39%]
[00:00:05] 0% [44 Packages store 0 B] [40 InRelease gpgv 20.8 kB] [56 Packages 101 kB/257 kB 39%]
[00:00:05]                                                                                       
[00:00:05] 97% [44 Packages store 0 B] [56 Packages 101 kB/257 kB 39%]
[00:00:05]                                                            
[00:00:05] 98% [44 Packages store 0 B]
[00:00:05]                            
[00:00:05] Get:57 http://apt.postgresql.org/pub/repos/apt bionic-pgdg/main amd64 Packages [257 kB]
[00:00:05] 
[00:00:06] 99% [44 Packages store 0 B] [57 Packages 249 kB/257 kB 97%]
[00:00:06]                                                            
[00:00:06] 99% [57 Packages 249 kB/257 kB 97%]
[00:00:06] 99% [45 Packages store 0 B] [57 Packages 249 kB/257 kB 97%]
[00:00:06]                                                            
[00:00:06] 99% [45 Packages store 0 B]
[00:00:06]                            
[00:00:06] 99% [Working]
[00:00:06] 99% [46 Translation-en store 0 B]
[00:00:06]                                  
[00:00:06] 99% [Working]
[00:00:06] 99% [47 Packages store 0 B]
[00:00:06]                            
[00:00:06] 99% [Working]
[00:00:06] 99% [48 Translation-en store 0 B]
[00:00:06]                                  
[00:00:06] 99% [Working]
[00:00:06] 99% [49 Packages store 0 B]
[00:00:06]                            
[00:00:06] 99% [Working]
[00:00:06] 99% [50 Packages store 0 B]
[00:00:06]                            
[00:00:06] 99% [Working]
[00:00:06] 99% [51 Translation-en store 0 B]
[00:00:06]                                  
[00:00:06] 100% [Working]
[00:00:06] 100% [52 Packages store 0 B]
[00:00:06]                             
[00:00:06] 100% [Working]
[00:00:06] 100% [53 Packages store 0 B]
[00:00:06]                             
[00:00:06] 100% [Working]
[00:00:06] 100% [54 Packages store 0 B]
[00:00:06]                             
[00:00:06] 100% [Working]
[00:00:06] 100% [55 Packages store 0 B]
[00:00:06]                             
[00:00:06] 100% [Working]
[00:00:06] 100% [56 Packages store 0 B]
[00:00:06]                             
[00:00:06] 100% [Working]
[00:00:06] 100% [57 Packages store 0 B]
[00:00:06]                             
[00:00:06] 100% [Working]
[00:00:06]               
[00:00:06] Fetched 17.5 MB in 5s (3524 kB/s)
[00:00:11] 
[00:00:11] Reading package lists... 0%

[00:00:11] Reading package lists... 0%

[00:00:11] Reading package lists... 0%

[00:00:11] Reading package lists... 2%

[00:00:11] Reading package lists... 2%

[00:00:11] Reading package lists... 4%

[00:00:11] Reading package lists... 4%

[00:00:11] Reading package lists... 5%

[00:00:11] Reading package lists... 5%

[00:00:11] Reading package lists... 5%

[00:00:11] Reading package lists... 5%

[00:00:11] Reading package lists... 5%

[00:00:11] Reading package lists... 5%

[00:00:11] Reading package lists... 5%

[00:00:12] Reading package lists... 5%

[00:00:12] Reading package lists... 24%

[00:00:12] Reading package lists... 24%

[00:00:12] Reading package lists... 32%

[00:00:12] Reading package lists... 43%

[00:00:12] Reading package lists... 43%

[00:00:12] Reading package lists... 53%

[00:00:12] Reading package lists... 53%

[00:00:12] Reading package lists... 53%

[00:00:12] Reading package lists... 53%

[00:00:12] Reading package lists... 54%

[00:00:12] Reading package lists... 54%

[00:00:12] Reading package lists... 54%

[00:00:12] Reading package lists... 54%

[00:00:12] Reading package lists... 59%

[00:00:12] Reading package lists... 59%

[00:00:12] Reading package lists... 62%

[00:00:12] Reading package lists... 62%

[00:00:12] Reading package lists... 65%

[00:00:13] Reading package lists... 65%

[00:00:13] Reading package lists... 67%

[00:00:13] Reading package lists... 67%

[00:00:13] Reading package lists... 67%

[00:00:13] Reading package lists... 67%

[00:00:13] Reading package lists... 68%

[00:00:13] Reading package lists... 68%

[00:00:13] Reading package lists... 72%

[00:00:13] Reading package lists... 72%

[00:00:13] Reading package lists... 75%

[00:00:13] Reading package lists... 75%

[00:00:13] Reading package lists... 77%

[00:00:13] Reading package lists... 77%

[00:00:13] Reading package lists... 77%

[00:00:13] Reading package lists... 77%

[00:00:13] Reading package lists... 77%

[00:00:13] Reading package lists... 77%

[00:00:13] Reading package lists... 77%

[00:00:13] Reading package lists... 77%

[00:00:13] Reading package lists... 77%

[00:00:13] Reading package lists... 77%

[00:00:13] Reading package lists... 77%

[00:00:13] Reading package lists... 77%

[00:00:13] Reading package lists... 77%

[00:00:13] Reading package lists... 77%

[00:00:13] Reading package lists... 77%

[00:00:13] Reading package lists... 77%

[00:00:13] Reading package lists... 77%

[00:00:13] Reading package lists... 77%

[00:00:13] Reading package lists... 77%

[00:00:13] Reading package lists... 77%

[00:00:13] Reading package lists... 79%

[00:00:13] Reading package lists... 81%

[00:00:13] Reading package lists... 81%

[00:00:13] Reading package lists... 83%

[00:00:13] Reading package lists... 83%

[00:00:13] Reading package lists... 87%

[00:00:13] Reading package lists... 87%

[00:00:13] Reading package lists... 88%

[00:00:13] Reading package lists... 88%

[00:00:13] Reading package lists... 88%

[00:00:13] Reading package lists... 88%

[00:00:13] Reading package lists... 89%

[00:00:13] Reading package lists... 89%

[00:00:13] Reading package lists... 91%

[00:00:13] Reading package lists... 91%

[00:00:13] Reading package lists... 94%

[00:00:13] Reading package lists... 94%

[00:00:13] Reading package lists... 95%

[00:00:13] Reading package lists... 95%

[00:00:13] Reading package lists... 95%

[00:00:13] Reading package lists... 95%

[00:00:13] Reading package lists... 95%

[00:00:13] Reading package lists... 95%

[00:00:13] Reading package lists... 95%

[00:00:13] Reading package lists... 95%

[00:00:13] Reading package lists... 95%

[00:00:13] Reading package lists... 95%

[00:00:13] Reading package lists... 95%

[00:00:13] Reading package lists... 95%

[00:00:13] Reading package lists... 95%

[00:00:13] Reading package lists... 95%

[00:00:13] Reading package lists... 95%

[00:00:13] Reading package lists... 95%

[00:00:13] Reading package lists... 95%

[00:00:13] Reading package lists... 95%

[00:00:13] Reading package lists... 95%

[00:00:13] Reading package lists... 95%

[00:00:13] Reading package lists... 95%

[00:00:13] Reading package lists... 95%

[00:00:13] Reading package lists... 95%

[00:00:13] Reading package lists... 95%

[00:00:13] Reading package lists... 95%

[00:00:13] Reading package lists... 95%

[00:00:13] Reading package lists... 96%

[00:00:13] Reading package lists... 96%

[00:00:13] Reading package lists... 97%

[00:00:13] Reading package lists... 97%

[00:00:13] Reading package lists... 97%

[00:00:13] Reading package lists... 97%

[00:00:13] Reading package lists... 97%

[00:00:13] Reading package lists... 97%

[00:00:13] Reading package lists... 97%

[00:00:13] Reading package lists... 97%

[00:00:13] Reading package lists... 97%

[00:00:13] Reading package lists... 97%

[00:00:13] Reading package lists... 97%

[00:00:13] Reading package lists... 97%

[00:00:13] Reading package lists... 97%

[00:00:13] Reading package lists... 97%

[00:00:13] Reading package lists... 97%

[00:00:13] Reading package lists... 97%

[00:00:13] Reading package lists... 97%

[00:00:13] Reading package lists... 97%

[00:00:13] Reading package lists... 97%

[00:00:13] Reading package lists... 97%

[00:00:13] Reading package lists... 97%

[00:00:13] Reading package lists... 97%

[00:00:13] Reading package lists... 97%

[00:00:13] Reading package lists... 97%

[00:00:13] Reading package lists... 97%

[00:00:13] Reading package lists... 97%

[00:00:13] Reading package lists... 97%

[00:00:13] Reading package lists... 97%

[00:00:13] Reading package lists... 97%

[00:00:13] Reading package lists... 97%

[00:00:13] Reading package lists... 97%

[00:00:13] Reading package lists... 97%

[00:00:13] Reading package lists... 97%

[00:00:13] Reading package lists... 97%

[00:00:13] Reading package lists... 97%

[00:00:13] Reading package lists... 97%

[00:00:13] Reading package lists... 97%

[00:00:13] Reading package lists... 97%

[00:00:13] Reading package lists... 97%

[00:00:13] Reading package lists... 97%

[00:00:13] Reading package lists... 97%

[00:00:13] Reading package lists... 97%

[00:00:13] Reading package lists... 97%

[00:00:13] Reading package lists... 97%

[00:00:13] Reading package lists... 97%

[00:00:13] Reading package lists... 97%

[00:00:13] Reading package lists... 97%

[00:00:13] Reading package lists... 97%

[00:00:13] Reading package lists... 98%

[00:00:13] Reading package lists... 98%

[00:00:13] Reading package lists... 99%

[00:00:13] Reading package lists... 99%

[00:00:13] Reading package lists... 99%

[00:00:13] Reading package lists... 99%

[00:00:13] Reading package lists... 99%

[00:00:13] Reading package lists... 99%

[00:00:13] Reading package lists... 99%

[00:00:13] Reading package lists... 99%

[00:00:13] Reading package lists... 99%

[00:00:13] Reading package lists... 99%

[00:00:13] Reading package lists... 99%

[00:00:13] Reading package lists... 99%

[00:00:13] Reading package lists... 99%

[00:00:13] Reading package lists... 99%

[00:00:13] Reading package lists... Done

[00:00:13] N: Skipping acquire of configured file 'contrib/binary-i386/Packages' as repository 'http://download.virtualbox.org/virtualbox/debian bionic InRelease' doesn't support architecture 'i386'
[00:00:13] sudo apt-get install python3-pip -y
[00:00:13] 
[00:00:13] Reading package lists... 0%

[00:00:13] Reading package lists... 100%

[00:00:13] Reading package lists... Done

[00:00:13] 
[00:00:13] Building dependency tree... 0%

[00:00:13] Building dependency tree... 0%

[00:00:13] Building dependency tree... 50%

[00:00:14] Building dependency tree... 50%

[00:00:14] Building dependency tree       

[00:00:14] 
[00:00:14] Reading state information... 0%

[00:00:14] Reading state information... 0%

[00:00:14] Reading state information... Done

[00:00:14] The following additional packages will be installed:
[00:00:14]   dh-python libpython3-dev libpython3.6-dev python-pip-whl python3-crypto python3-dev python3-keyring python3-keyrings.alt python3-secretstorage python3-setuptools python3-wheel python3-xdg python3.6-dev
[00:00:14] Suggested packages:
[00:00:14]   python-crypto-doc gnome-keyring libkf5wallet-bin gir1.2-gnomekeyring-1.0 python-secretstorage-doc python-setuptools-doc
[00:00:14] The following NEW packages will be installed:
[00:00:14]   dh-python libpython3-dev libpython3.6-dev python-pip-whl python3-crypto python3-dev python3-keyring python3-keyrings.alt python3-pip python3-secretstorage python3-setuptools python3-wheel python3-xdg python3.6-dev
[00:00:14] 0 upgraded, 14 newly installed, 0 to remove and 86 not upgraded.
[00:00:14] Need to get 47.9 MB of archives.
[00:00:14] After this operation, 83.0 MB of additional disk space will be used.
[00:00:14] 
[00:00:14] 0% [Working]
[00:00:14]             
[00:00:14] Get:1 http://us.archive.ubuntu.com/ubuntu bionic/main amd64 dh-python all 3.20180325ubuntu2 [89.2 kB]
[00:00:14] 
[00:00:14] 0% [1 dh-python 14.2 kB/89.2 kB 16%]
[00:00:14]                                     
[00:00:14] 2% [Working]
[00:00:14]             
[00:00:14] Get:2 http://us.archive.ubuntu.com/ubuntu bionic-updates/main amd64 libpython3.6-dev amd64 3.6.9-1~18.04ubuntu1.6 [44.9 MB]
[00:00:14] 
[00:00:15] 2% [2 libpython3.6-dev 5505 B/44.9 MB 0%]
[00:00:15] 41% [2 libpython3.6-dev 23.5 MB/44.9 MB 52%]
[00:00:15]                                             
[00:00:15] 78% [Working]
[00:00:15]              
[00:00:15] Get:3 http://us.archive.ubuntu.com/ubuntu bionic-updates/main amd64 libpython3-dev amd64 3.6.7-1~18.04 [7328 B]
[00:00:15] 
[00:00:15] 78% [3 libpython3-dev 7328 B/7328 B 100%]
[00:00:15]                                          
[00:00:15] 79% [Working]
[00:00:15]              
[00:00:15] Get:4 http://us.archive.ubuntu.com/ubuntu bionic-updates/universe amd64 python-pip-whl all 9.0.1-2.3~ubuntu1.18.04.5 [1653 kB]
[00:00:15] 
[00:00:15] 80% [4 python-pip-whl 57.1 kB/1653 kB 3%]
[00:00:15]                                          
[00:00:15] 84% [Working]
[00:00:15]              
[00:00:15] Get:5 http://us.archive.ubuntu.com/ubuntu bionic/main amd64 python3-crypto amd64 2.6.1-8ubuntu2 [244 kB]
[00:00:15] 
[00:00:15] 84% [5 python3-crypto 42.5 kB/244 kB 17%]
[00:00:15]                                          
[00:00:15] 85% [Waiting for headers]
[00:00:15]                          
[00:00:15] Get:6 http://us.archive.ubuntu.com/ubuntu bionic-updates/main amd64 python3.6-dev amd64 3.6.9-1~18.04ubuntu1.6 [508 kB]
[00:00:15] 
[00:00:15] 86% [6 python3.6-dev 60.2 kB/508 kB 12%]
[00:00:15]                                         
[00:00:15] 88% [Working]
[00:00:15]              
[00:00:15] Get:7 http://us.archive.ubuntu.com/ubuntu bionic-updates/main amd64 python3-dev amd64 3.6.7-1~18.04 [1288 B]
[00:00:15] 
[00:00:15] 89% [Waiting for headers]
[00:00:15]                          
[00:00:15] Get:8 http://us.archive.ubuntu.com/ubuntu bionic/main amd64 python3-secretstorage all 2.3.1-2 [12.1 kB]
[00:00:15] 
[00:00:15] 91% [Waiting for headers]
[00:00:15]                          
[00:00:15] Get:9 http://us.archive.ubuntu.com/ubuntu bionic/main amd64 python3-keyring all 10.6.0-1 [26.7 kB]
[00:00:15] 
[00:00:15] 91% [9 python3-keyring 26.7 kB/26.7 kB 100%]
[00:00:15]                                             
[00:00:15] 92% [Working]
[00:00:15]              
[00:00:15] Get:10 http://us.archive.ubuntu.com/ubuntu bionic/main amd64 python3-keyrings.alt all 3.0-1 [16.6 kB]
[00:00:15] 
[00:00:15] 92% [10 python3-keyrings.alt 16.6 kB/16.6 kB 100%]
[00:00:15]                                                   
[00:00:15] Get:11 http://us.archive.ubuntu.com/ubuntu bionic-updates/universe amd64 python3-pip all 9.0.1-2.3~ubuntu1.18.04.5 [114 kB]
[00:00:15] 
[00:00:15]                                                   
[00:00:15] 94% [11 python3-pip 65.5 kB/114 kB 58%]
[00:00:15]                                        
[00:00:15] 95% [Working]
[00:00:15]              
[00:00:15] Get:12 http://us.archive.ubuntu.com/ubuntu bionic/main amd64 python3-setuptools all 39.0.1-2 [248 kB]
[00:00:15] 
[00:00:15] 95% [12 python3-setuptools 35.5 kB/248 kB 14%]
[00:00:15]                                               
[00:00:15] 97% [Working]
[00:00:15]              
[00:00:15] Get:13 http://us.archive.ubuntu.com/ubuntu bionic/universe amd64 python3-wheel all 0.30.0-0.2 [36.5 kB]
[00:00:15] 
[00:00:15] 97% [13 python3-wheel 2615 B/36.5 kB 7%]
[00:00:15]                                         
[00:00:15] 99% [Working]
[00:00:15]              
[00:00:15] Get:14 http://us.archive.ubuntu.com/ubuntu bionic-updates/main amd64 python3-xdg all 0.25-4ubuntu1.1 [31.3 kB]
[00:00:15] 
[00:00:15] 99% [14 python3-xdg 13.0 kB/31.3 kB 42%]
[00:00:15]                                         
[00:00:15] 100% [Working]
[00:00:15]               
[00:00:15] Fetched 47.9 MB in 1s (43.1 MB/s)
[00:00:16] Selecting previously unselected package dh-python.

[00:00:16] (Reading database ... 
[00:00:16] (Reading database ... 5%
[00:00:16] (Reading database ... 10%
[00:00:16] (Reading database ... 15%
[00:00:16] (Reading database ... 20%
[00:00:16] (Reading database ... 25%
[00:00:16] (Reading database ... 30%
[00:00:16] (Reading database ... 35%
[00:00:16] (Reading database ... 40%
[00:00:16] (Reading database ... 45%
[00:00:16] (Reading database ... 50%
[00:00:16] (Reading database ... 55%
[00:00:16] (Reading database ... 60%
[00:00:16] (Reading database ... 65%
[00:00:16] (Reading database ... 70%
[00:00:16] (Reading database ... 75%
[00:00:16] (Reading database ... 80%
[00:00:16] (Reading database ... 85%
[00:00:16] (Reading database ... 90%
[00:00:17] (Reading database ... 95%
[00:00:17] (Reading database ... 100%
[00:00:17] (Reading database ... 323029 files and directories currently installed.)

[00:00:17] Preparing to unpack .../00-dh-python_3.20180325ubuntu2_all.deb ...

[00:00:17] Unpacking dh-python (3.20180325ubuntu2) ...

[00:00:17] Selecting previously unselected package libpython3.6-dev:amd64.

[00:00:17] Preparing to unpack .../01-libpython3.6-dev_3.6.9-1~18.04ubuntu1.6_amd64.deb ...

[00:00:17] Unpacking libpython3.6-dev:amd64 (3.6.9-1~18.04ubuntu1.6) ...

[00:00:20] Selecting previously unselected package libpython3-dev:amd64.

[00:00:20] Preparing to unpack .../02-libpython3-dev_3.6.7-1~18.04_amd64.deb ...

[00:00:20] Unpacking libpython3-dev:amd64 (3.6.7-1~18.04) ...

[00:00:20] Selecting previously unselected package python-pip-whl.

[00:00:20] Preparing to unpack .../03-python-pip-whl_9.0.1-2.3~ubuntu1.18.04.5_all.deb ...

[00:00:20] Unpacking python-pip-whl (9.0.1-2.3~ubuntu1.18.04.5) ...

[00:00:20] Selecting previously unselected package python3-crypto.

[00:00:20] Preparing to unpack .../04-python3-crypto_2.6.1-8ubuntu2_amd64.deb ...

[00:00:20] Unpacking python3-crypto (2.6.1-8ubuntu2) ...

[00:00:20] Selecting previously unselected package python3.6-dev.

[00:00:20] Preparing to unpack .../05-python3.6-dev_3.6.9-1~18.04ubuntu1.6_amd64.deb ...

[00:00:20] Unpacking python3.6-dev (3.6.9-1~18.04ubuntu1.6) ...

[00:00:20] Selecting previously unselected package python3-dev.

[00:00:20] Preparing to unpack .../06-python3-dev_3.6.7-1~18.04_amd64.deb ...

[00:00:20] Unpacking python3-dev (3.6.7-1~18.04) ...

[00:00:20] Selecting previously unselected package python3-secretstorage.

[00:00:20] Preparing to unpack .../07-python3-secretstorage_2.3.1-2_all.deb ...

[00:00:20] Unpacking python3-secretstorage (2.3.1-2) ...

[00:00:20] Selecting previously unselected package python3-keyring.

[00:00:20] Preparing to unpack .../08-python3-keyring_10.6.0-1_all.deb ...

[00:00:20] Unpacking python3-keyring (10.6.0-1) ...

[00:00:20] Selecting previously unselected package python3-keyrings.alt.

[00:00:20] Preparing to unpack .../09-python3-keyrings.alt_3.0-1_all.deb ...

[00:00:20] Unpacking python3-keyrings.alt (3.0-1) ...

[00:00:21] Selecting previously unselected package python3-pip.

[00:00:21] Preparing to unpack .../10-python3-pip_9.0.1-2.3~ubuntu1.18.04.5_all.deb ...

[00:00:21] Unpacking python3-pip (9.0.1-2.3~ubuntu1.18.04.5) ...

[00:00:21] Selecting previously unselected package python3-setuptools.

[00:00:21] Preparing to unpack .../11-python3-setuptools_39.0.1-2_all.deb ...

[00:00:21] Unpacking python3-setuptools (39.0.1-2) ...

[00:00:21] Selecting previously unselected package python3-wheel.

[00:00:21] Preparing to unpack .../12-python3-wheel_0.30.0-0.2_all.deb ...

[00:00:21] Unpacking python3-wheel (0.30.0-0.2) ...

[00:00:21] Selecting previously unselected package python3-xdg.

[00:00:21] Preparing to unpack .../13-python3-xdg_0.25-4ubuntu1.1_all.deb ...

[00:00:21] Unpacking python3-xdg (0.25-4ubuntu1.1) ...

[00:00:21] Setting up python-pip-whl (9.0.1-2.3~ubuntu1.18.04.5) ...

[00:00:21] Setting up python3-crypto (2.6.1-8ubuntu2) ...

[00:00:21] Setting up python3-xdg (0.25-4ubuntu1.1) ...

[00:00:21] Setting up python3-keyrings.alt (3.0-1) ...

[00:00:22] Setting up python3-wheel (0.30.0-0.2) ...

[00:00:22] Setting up libpython3.6-dev:amd64 (3.6.9-1~18.04ubuntu1.6) ...

[00:00:22] Setting up python3-pip (9.0.1-2.3~ubuntu1.18.04.5) ...

[00:00:22] Setting up python3-setuptools (39.0.1-2) ...

[00:00:22] Setting up python3.6-dev (3.6.9-1~18.04ubuntu1.6) ...

[00:00:22] Setting up python3-secretstorage (2.3.1-2) ...

[00:00:23] Setting up dh-python (3.20180325ubuntu2) ...

[00:00:23] Setting up libpython3-dev:amd64 (3.6.7-1~18.04) ...

[00:00:23] Setting up python3-keyring (10.6.0-1) ...

[00:00:23] Setting up python3-dev (3.6.7-1~18.04) ...

[00:00:23] Processing triggers for man-db (2.8.3-2ubuntu0.1) ...

[00:00:26] pip3 install -r requirements.txt
[00:00:27] Collecting requests (from -r requirements.txt (line 1))
[00:00:28]   Downloading https://files.pythonhosted.org/packages/2d/61/08076519c80041bc0ffa1a8af0cbd3bf3e2b62af10435d269a9d0f40564d/requests-2.27.1-py2.py3-none-any.whl (63kB)
[00:00:28] 
[00:00:28]     16% |█████▏                          | 10kB 36.7MB/s eta 0:00:01
[00:00:28]     32% |██████████▍                     | 20kB 27.5MB/s eta 0:00:01
[00:00:28]     48% |███████████████▋                | 30kB 13.6MB/s eta 0:00:01
[00:00:28]     64% |████████████████████▊           | 40kB 5.8MB/s eta 0:00:01
[00:00:28]     81% |██████████████████████████      | 51kB 6.8MB/s eta 0:00:01
[00:00:28]     97% |███████████████████████████████▏| 61kB 7.3MB/s eta 0:00:01
[00:00:28]     100% |████████████████████████████████| 71kB 5.5MB/s 
[00:00:28] Collecting idna<4,>=2.5; python_version >= "3" (from requests->-r requirements.txt (line 1))
[00:00:28]   Downloading https://files.pythonhosted.org/packages/04/a2/d918dcd22354d8958fe113e1a3630137e0fc8b44859ade3063982eacd2a4/idna-3.3-py3-none-any.whl (61kB)
[00:00:28] 
[00:00:28]     16% |█████▍                          | 10kB 27.1MB/s eta 0:00:01
[00:00:28]     33% |██████████▊                     | 20kB 29.8MB/s eta 0:00:01
[00:00:28]     50% |████████████████                | 30kB 33.0MB/s eta 0:00:01
[00:00:28]     66% |█████████████████████▍          | 40kB 34.1MB/s eta 0:00:01
[00:00:28]     83% |██████████████████████████▉     | 51kB 34.8MB/s eta 0:00:01
[00:00:28]     100% |████████████████████████████████| 61kB 10.3MB/s 
[00:00:28] Collecting urllib3<1.27,>=1.21.1 (from requests->-r requirements.txt (line 1))
[00:00:28]   Downloading https://files.pythonhosted.org/packages/ec/03/062e6444ce4baf1eac17a6a0ebfe36bb1ad05e1df0e20b110de59c278498/urllib3-1.26.9-py2.py3-none-any.whl (138kB)
[00:00:28] 
[00:00:28]     7% |██▍                             | 10kB 31.3MB/s eta 0:00:01
[00:00:28]     14% |████▊                           | 20kB 33.2MB/s eta 0:00:01
[00:00:28]     22% |███████                         | 30kB 36.3MB/s eta 0:00:01
[00:00:28]     29% |█████████▍                      | 40kB 35.6MB/s eta 0:00:01
[00:00:28]     36% |███████████▉                    | 51kB 35.7MB/s eta 0:00:01
[00:00:28]     44% |██████████████▏                 | 61kB 37.3MB/s eta 0:00:01
[00:00:28]     51% |████████████████▌               | 71kB 36.8MB/s eta 0:00:01
[00:00:28]     58% |██████████████████▉             | 81kB 36.8MB/s eta 0:00:01
[00:00:28]     66% |█████████████████████▏          | 92kB 37.6MB/s eta 0:00:01
[00:00:28]     73% |███████████████████████▋        | 102kB 37.9MB/s eta 0:00:01
[00:00:28]     81% |██████████████████████████      | 112kB 38.9MB/s eta 0:00:01
[00:00:28]     88% |████████████████████████████▎   | 122kB 39.6MB/s eta 0:00:01
[00:00:28]     95% |██████████████████████████████▋ | 133kB 15.1MB/s eta 0:00:01
[00:00:28]     100% |████████████████████████████████| 143kB 6.5MB/s 
[00:00:28] Collecting certifi>=2017.4.17 (from requests->-r requirements.txt (line 1))
[00:00:28]   Downloading https://files.pythonhosted.org/packages/37/45/946c02767aabb873146011e665728b680884cd8fe70dde973c640e45b775/certifi-2021.10.8-py2.py3-none-any.whl (149kB)
[00:00:28] 
[00:00:28]     6% |██▏                             | 10kB 26.4MB/s eta 0:00:01
[00:00:28]     13% |████▍                           | 20kB 28.3MB/s eta 0:00:01
[00:00:28]     20% |██████▋                         | 30kB 30.2MB/s eta 0:00:01
[00:00:28]     27% |████████▉                       | 40kB 31.3MB/s eta 0:00:01
[00:00:28]     34% |███████████                     | 51kB 32.0MB/s eta 0:00:01
[00:00:28]     41% |█████████████▏                  | 61kB 32.8MB/s eta 0:00:01
[00:00:28]     48% |███████████████▍                | 71kB 33.2MB/s eta 0:00:01
[00:00:28]     54% |█████████████████▋              | 81kB 33.4MB/s eta 0:00:01
[00:00:28]     61% |███████████████████▊            | 92kB 33.1MB/s eta 0:00:01
[00:00:28]     68% |██████████████████████          | 102kB 32.3MB/s eta 0:00:01
[00:00:28]     75% |████████████████████████▏       | 112kB 33.6MB/s eta 0:00:01
[00:00:28]     82% |██████████████████████████▍     | 122kB 34.0MB/s eta 0:00:01
[00:00:28]     89% |████████████████████████████▌   | 133kB 34.1MB/s eta 0:00:01
[00:00:28]     96% |██████████████████████████████▊ | 143kB 34.5MB/s eta 0:00:01
[00:00:28]     100% |████████████████████████████████| 153kB 7.7MB/s 
[00:00:28] Collecting charset-normalizer~=2.0.0; python_version >= "3" (from requests->-r requirements.txt (line 1))
[00:00:28]   Downloading https://files.pythonhosted.org/packages/06/b3/24afc8868eba069a7f03650ac750a778862dc34941a4bebeb58706715726/charset_normalizer-2.0.12-py3-none-any.whl
[00:00:28] Installing collected packages: idna, urllib3, certifi, charset-normalizer, requests
[00:00:29] Successfully installed certifi-2021.10.8 charset-normalizer-2.0.12 idna-3.3 requests-2.27.1 urllib3-1.26.9
[00:00:29] python3 restapitest3.py
[00:00:29] <?xml version="1.0" encoding="utf-8"?><soap:Envelope xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema"><soap:Body><AddResponse xmlns="http://tempuri.org/"><AddResult>7</AddResult></AddResponse></soap:Body></soap:Envelope>
[00:00:29] ============================================================
[00:00:29] <?xml version="1.0" encoding="utf-8"?><soap:Envelope xmlns:soap="http://www.w3.org/2003/05/soap-envelope" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema"><soap:Body><SubtractResponse xmlns="http://tempuri.org/"><SubtractResult>1</SubtractResult></SubtractResponse></soap:Body></soap:Envelope>
[00:00:29] ============================================================
[00:00:30] <?xml version="1.0" encoding="utf-8"?><soap:Envelope xmlns:soap="http://www.w3.org/2003/05/soap-envelope" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema"><soap:Body><FahrenheitToCelsiusResponse xmlns="https://www.w3schools.com/xml/"><FahrenheitToCelsiusResult>40</FahrenheitToCelsiusResult></FahrenheitToCelsiusResponse></soap:Body></soap:Envelope>
[00:00:30] ============================================================
[00:00:30] <?xml version="1.0" encoding="utf-8"?>

[00:00:30] <soap:Envelope xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">

[00:00:30]   <soap:Body>

[00:00:30]     <m:NumberToWordsResponse xmlns:m="http://www.dataaccess.com/webservicesserver/">

[00:00:30]       <m:NumberToWordsResult>one hundred and eighty nine </m:NumberToWordsResult>

[00:00:30]     </m:NumberToWordsResponse>

[00:00:30]   </soap:Body>

[00:00:30] </soap:Envelope>
[00:00:30] python3 restapitest2.py
[00:00:30] python3 findtag.py
[00:00:31] === Before namespaces finding
[00:00:31] <Element '{http://schemas.xmlsoap.org/soap/envelope/}Body' at 0x7f6bea489908>
[00:00:31] <Element '{http://tempuri.org/}AddResponse' at 0x7f6bea4648b8>
[00:00:31] <Element '{http://tempuri.org/}AddResult' at 0x7f6bea464f48>
[00:00:31] === After namespaces finding
[00:00:31] 7
[00:00:31] python3 findrresult.py
[00:00:33] Build completed

```