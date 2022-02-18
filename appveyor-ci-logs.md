```shell
[00:00:00] Build started
[00:00:02] git clone -q --branch=main https://github.com/hemanth22/python-restapi.git /home/appveyor/projects/python-restapi
[00:00:03] git checkout -qf 06c2aeae3920b168a0586916036dd24d89e0e71f
[00:00:04] Running "test_script" scripts
[00:00:04] ls -ltrh
[00:00:04] total 68K
[00:00:04] -rw-r--r-- 1 appveyor appveyor 790 Feb 18 17:18 restapitest2.py
[00:00:04] -rw-r--r-- 1 appveyor appveyor 599 Feb 18 17:18 restapitest.py
[00:00:04] -rw-r--r-- 1 appveyor appveyor   9 Feb 18 17:18 requirements.txt
[00:00:04] -rw-r--r-- 1 appveyor appveyor 434 Feb 18 17:18 findtag.py
[00:00:04] -rw-r--r-- 1 appveyor appveyor 753 Feb 18 17:18 findrresult.py
[00:00:04] -rw-r--r-- 1 appveyor appveyor 368 Feb 18 17:18 calc.xml
[00:00:04] -rw-r--r-- 1 appveyor appveyor 243 Feb 18 17:18 appveyor.yml
[00:00:04] -rw-r--r-- 1 appveyor appveyor  38 Feb 18 17:18 README.md
[00:00:04] -rw-r--r-- 1 appveyor appveyor 34K Feb 18 17:18 LICENSE
[00:00:04] sudo apt-get update
[00:00:05] 
[00:00:05] 0% [Working]
[00:00:05]             
[00:00:05] Get:1 http://download.virtualbox.org/virtualbox/debian bionic InRelease [4432 B]
[00:00:05] 
[00:00:05] 0% [Waiting for headers] [Connected to packages.microsoft.com (13.90.56.68)] [Connected to download.docker.com (108.156.91.7)] [Waiting for headers] [Connected to repo.mongodb.org (108.156.91.7)] [Waiting for headers] [Connected to package
[00:00:05]                                                                                                                                                                                                                                                
[00:00:05] Hit:2 http://us.archive.ubuntu.com/ubuntu bionic InRelease
[00:00:05] 
[00:00:05]                                                                                                                                                                                                                                                
[00:00:05] Get:3 http://us.archive.ubuntu.com/ubuntu bionic-updates InRelease [88.7 kB]
[00:00:05] 
[00:00:05]                                                                                                                                                                                                                                                
[00:00:05] Get:4 http://ppa.launchpad.net/rabbitmq/rabbitmq-erlang/ubuntu bionic InRelease [15.9 kB]
[00:00:05] 
[00:00:05] 0% [3 InRelease 88.7 kB/88.7 kB 100%] [Connected to packages.microsoft.com (13.90.56.68)] [Connected to download.docker.com (108.156.91.7)] [Waiting for headers] [Connected to repo.mongodb.org (108.156.91.7)] [4 InRelease 15.9 kB/15.9 kB 1
[00:00:05]                                                                                                                                                                                                                                                
[00:00:05] Get:6 http://us.archive.ubuntu.com/ubuntu bionic-backports InRelease [74.6 kB]
[00:00:05] 
[00:00:05]                                                                                                                                                                                                                                                
[00:00:05] Get:7 http://apt.postgresql.org/pub/repos/apt bionic-pgdg InRelease [110 kB]
[00:00:05] 
[00:00:05] 0% [1 InRelease gpgv 4432 B] [6 InRelease 74.6 kB/74.6 kB 100%] [Connected to packages.microsoft.com (13.90.56.68)] [Connected to download.docker.com (108.156.91.7)] [7 InRelease 14.2 kB/110 kB 13%] [Waiting for headers] [Connecting to ppa
[00:00:05]                                                                                                                                                                                                                                                
[00:00:05] Get:8 https://download.docker.com/linux/ubuntu bionic InRelease [64.4 kB]
[00:00:05] 
[00:00:05] 0% [1 InRelease gpgv 4432 B] [Waiting for headers] [Connecting to apt.llvm.org] [Connected to packages.microsoft.com (13.90.56.68)] [7 InRelease 14.2 kB/110 kB 13%] [Waiting for headers] [Connecting to ppa.launchpad.net (91.189.95.85)] [Co
[00:00:05]                                                                                                                                                                                                                                                
[00:00:05] Get:9 http://us.archive.ubuntu.com/ubuntu bionic-security InRelease [88.7 kB]
[00:00:05] 
[00:00:05]                                                                                                                                                                                                                                                
[00:00:05] Get:11 https://packages.microsoft.com/ubuntu/18.04/prod bionic InRelease [4003 B]
[00:00:05] 
[00:00:05]                                                                                                                                                                                                                                                
[00:00:05] Get:12 https://packages.microsoft.com/ubuntu/18.04/mssql-server-2019 bionic InRelease [10.5 kB]
[00:00:05] 
[00:00:05]                                                                                                                                                                                                                                                
[00:00:05] Ign:13 https://repo.mongodb.org/apt/ubuntu bionic/mongodb-org/5.0 InRelease
[00:00:05] 
[00:00:05] 0% [1 InRelease gpgv 4432 B] [9 InRelease 88.7 kB/88.7 kB 100%] [Connecting to apt.llvm.org (199.232.198.49)] [Waiting for headers] [7 InRelease 43.2 kB/110 kB 39%] [Connecting to ppa.launchpad.net (91.189.95.85)] [Waiting for headers] [Wa
[00:00:05]                                                                                                                                                                                                                                                
[00:00:05] Get:15 https://packages.microsoft.com/repos/azure-cli bionic InRelease [3965 B]
[00:00:05] 
[00:00:05]                                                                                                                                                                                                                                                
[00:00:05] Get:16 http://ppa.launchpad.net/ubuntu-mozilla-security/ppa/ubuntu bionic InRelease [15.4 kB]
[00:00:05] 
[00:00:05]                                                                                                                                                                                                                                                
[00:00:05] Get:18 https://dl.yarnpkg.com/debian stable InRelease [17.1 kB]
[00:00:05] 
[00:00:05]                                                                                                                                                                                                                                                
[00:00:05] Get:19 https://dl.google.com/linux/chrome/deb stable InRelease [1811 B]
[00:00:05] 
[00:00:05]                                                                                                                                                                                                                                                
[00:00:05] Get:20 https://packages.cloud.google.com/apt cloud-sdk InRelease [6745 B]
[00:00:05] 
[00:00:05]                                                                                                                                                                                                                                                
[00:00:05] 0% [Connected to download.mono-project.com (72.21.81.200)] [1 InRelease gpgv 4432 B] [Waiting for headers] [7 InRelease 89.3 kB/110 kB 81%] [16 InRelease 15.4 kB/15.4 kB 100%] [Connecting to packagecloud.io (52.9.225.242)]
[00:00:05]                                                                                                                                                                                                                               
[00:00:05] Hit:5 https://download.mono-project.com/repo/ubuntu stable-bionic InRelease
[00:00:05] 
[00:00:05] 0% [Connecting to apt.llvm.org (199.232.198.49)] [1 InRelease gpgv 4432 B] [7 InRelease 89.3 kB/110 kB 81%] [Waiting for headers] [Connecting to ppa.launchpad.net (91.189.95.85)] [Connected to packagecloud.io (52.9.225.242)]
[00:00:05]                                                                                                                                                                                                                                 
[00:00:05] Get:22 https://repo.mongodb.org/apt/ubuntu bionic/mongodb-org/5.0 Release [5391 B]
[00:00:05] 
[00:00:05]                                                                                                                                                                                                                                 
[00:00:05] 0% [Connecting to apt.llvm.org (199.232.198.49)] [1 InRelease gpgv 4432 B] [7 InRelease 89.3 kB/110 kB 81%] [Connecting to ppa.launchpad.net (91.189.95.85)] [Connected to packagecloud.io (52.9.225.242)]
[00:00:05]                                                                                                                                                                                                           
[00:00:05] Get:23 https://repo.mongodb.org/apt/ubuntu bionic/mongodb-org/5.0 Release.gpg [801 B]
[00:00:05] 
[00:00:05] 0% [Connecting to d28dx6y1hfq314.cloudfront.net] [Connected to apt.llvm.org (199.232.198.49)] [1 InRelease gpgv 4432 B] [7 InRelease 110 kB/110 kB 100%] [Waiting for headers] [Connected to packagecloud.io (52.9.225.242)]
[00:00:05]                                                                                                                                                                                                                             
[00:00:05] Hit:10 https://apt.llvm.org/bionic llvm-toolchain-bionic-9 InRelease
[00:00:05] 
[00:00:05]                                                                                                                                                                                                                             
[00:00:05] 0% [Connected to d28dx6y1hfq314.cloudfront.net (108.159.224.16)] [1 InRelease gpgv 4432 B] [7 InRelease 110 kB/110 kB 100%] [Waiting for headers] [Connected to packagecloud.io (52.9.225.242)]
[00:00:05]                                                                                                                                                                                                
[00:00:05] Get:24 http://ppa.launchpad.net/git-core/ppa/ubuntu bionic InRelease [20.8 kB]
[00:00:05] 
[00:00:05] 0% [Connected to d28dx6y1hfq314.cloudfront.net (108.159.224.16)] [1 InRelease gpgv 4432 B] [7 InRelease 110 kB/110 kB 100%] [24 InRelease 5468 B/20.8 kB 26%] [Connected to packagecloud.io (52.9.225.242)]
[00:00:05]                                                                                                                                                                                                            
[00:00:05] 0% [Connected to d28dx6y1hfq314.cloudfront.net (108.159.224.16)] [Waiting for headers] [1 InRelease gpgv 4432 B] [24 InRelease 11.3 kB/20.8 kB 54%] [Connected to packagecloud.io (52.9.225.242)]
[00:00:05]                                                                                                                                                                                                  
[00:00:05] Hit:14 https://apt.llvm.org/bionic llvm-toolchain-bionic-10 InRelease
[00:00:05] 
[00:00:05]                                                                                                                                                                                                  
[00:00:05] 0% [Connected to d28dx6y1hfq314.cloudfront.net (108.159.224.16)] [Waiting for headers] [1 InRelease gpgv 4432 B] [24 InRelease 14.2 kB/20.8 kB 68%] [Waiting for headers]
[00:00:05]                                                                                                                                                                          
[00:00:05] Hit:21 https://apt.llvm.org/bionic llvm-toolchain-bionic-11 InRelease
[00:00:05] 
[00:00:05]                                                                                                                                                                          
[00:00:06] 0% [Waiting for headers] [1 InRelease gpgv 4432 B] [24 InRelease 14.2 kB/20.8 kB 68%] [Waiting for headers]
[00:00:06] 0% [Waiting for headers] [1 InRelease gpgv 4432 B] [Connecting to ppa.launchpad.net (91.189.95.85)] [Waiting for headers]
[00:00:06]                                                                                                                          
[00:00:06] 0% [Waiting for headers] [1 InRelease gpgv 4432 B] [Connecting to ppa.launchpad.net (91.189.95.85)]
[00:00:06]                                                                                                    
[00:00:06] Get:17 https://packagecloud.io/rabbitmq/rabbitmq-server/ubuntu bionic InRelease [25.0 kB]
[00:00:06] 
[00:00:06]                                                                                                    
[00:00:06] 0% [17 InRelease 17.6 kB/25.0 kB 70%] [1 InRelease gpgv 4432 B] [Waiting for headers]
[00:00:06]                                                                                      
[00:00:06] Hit:26 http://ppa.launchpad.net/openjdk-r/ppa/ubuntu bionic InRelease
[00:00:06] 
[00:00:06]                                                                                      
[00:00:06] 0% [17 InRelease 17.6 kB/25.0 kB 70%] [1 InRelease gpgv 4432 B]
[00:00:06] 0% [17 InRelease 17.6 kB/25.0 kB 70%] [Connecting to ppa.launchpad.net (91.189.95.85)]
[00:00:06] 0% [17 InRelease 17.6 kB/25.0 kB 70%] [2 InRelease gpgv 242 kB] [Waiting for headers] [Connecting to ppa.launchpad.net (91.189.95.85)]
[00:00:06]                                                                                                                                       
[00:00:06] Get:27 http://download.virtualbox.org/virtualbox/debian bionic/contrib amd64 Packages [1896 B]
[00:00:06] 
[00:00:06]                                                                                                                                       
[00:00:06] 0% [17 InRelease 25.0 kB/25.0 kB 100%] [2 InRelease gpgv 242 kB] [Connecting to ppa.launchpad.net (91.189.95.85)]
[00:00:06]                                                                                                                  
[00:00:06] 0% [2 InRelease gpgv 242 kB] [Connecting to ppa.launchpad.net (91.189.95.85)]
[00:00:06] 0% [27 Packages store 0 B] [Waiting for headers] [2 InRelease gpgv 242 kB] [Connecting to ppa.launchpad.net (91.189.95.85)]
[00:00:06]                                                                                                                            
[00:00:06] 0% [Waiting for headers] [2 InRelease gpgv 242 kB] [Connecting to ppa.launchpad.net (91.189.95.85)]
[00:00:06]                                                                                                    
[00:00:06] Get:25 https://packagecloud.io/github/git-lfs/ubuntu bionic InRelease [24.4 kB]
[00:00:06] 
[00:00:06]                                                                                                    
[00:00:06] 0% [25 InRelease 8604 B/24.4 kB 35%] [2 InRelease gpgv 242 kB] [Waiting for headers]
[00:00:06]                                                                                     
[00:00:06] Hit:28 http://ppa.launchpad.net/ubuntu-toolchain-r/test/ubuntu bionic InRelease
[00:00:06] 
[00:00:06]                                                                                     
[00:00:06] 0% [25 InRelease 8604 B/24.4 kB 35%] [2 InRelease gpgv 242 kB]
[00:00:06]                                                               
[00:00:06] 0% [2 InRelease gpgv 242 kB]
[00:00:06]                             
[00:00:06] 0% [Working]
[00:00:07] 0% [3 InRelease gpgv 88.7 kB]
[00:00:07]                              
[00:00:07] 0% [Working]
[00:00:07] 0% [4 InRelease gpgv 15.9 kB] [Waiting for headers]
[00:00:07]                                                    
[00:00:07] Get:29 http://us.archive.ubuntu.com/ubuntu bionic-updates/main i386 Packages [1417 kB]
[00:00:07] 
[00:00:07] 0% [4 InRelease gpgv 15.9 kB] [29 Packages 2685 B/1417 kB 0%]
[00:00:07]                                                              
[00:00:07] 0% [4 InRelease gpgv 15.9 kB]
[00:00:07] 0% [29 Packages store 0 B] [4 InRelease gpgv 15.9 kB]
[00:00:07]                                                      
[00:00:07] Get:30 http://us.archive.ubuntu.com/ubuntu bionic-updates/main amd64 Packages [2414 kB]
[00:00:07] 
[00:00:07] 0% [29 Packages store 0 B] [4 InRelease gpgv 15.9 kB] [30 Packages 131 kB/2414 kB 5%]
[00:00:07]                                                                                      
[00:00:07] 0% [29 Packages store 0 B] [4 InRelease gpgv 15.9 kB]
[00:00:07]                                                      
[00:00:07] Get:31 http://us.archive.ubuntu.com/ubuntu bionic-updates/main Translation-en [459 kB]
[00:00:07] 
[00:00:07] 0% [29 Packages store 0 B] [4 InRelease gpgv 15.9 kB] [31 Translation-en 0 B/459 kB 0%]
[00:00:07]                                                                                        
[00:00:07] 0% [29 Packages store 0 B] [4 InRelease gpgv 15.9 kB]
[00:00:07]                                                      
[00:00:07] Get:32 http://us.archive.ubuntu.com/ubuntu bionic-updates/restricted amd64 Packages [634 kB]
[00:00:07] 
[00:00:07] 0% [29 Packages store 0 B] [4 InRelease gpgv 15.9 kB] [32 Packages 0 B/634 kB 0%]
[00:00:07]                                                                                  
[00:00:07] 0% [29 Packages store 0 B] [4 InRelease gpgv 15.9 kB]
[00:00:07]                                                      
[00:00:07] Get:33 http://us.archive.ubuntu.com/ubuntu bionic-updates/restricted i386 Packages [31.2 kB]
[00:00:07] 
[00:00:07] 0% [29 Packages store 0 B] [4 InRelease gpgv 15.9 kB] [33 Packages 0 B/31.2 kB 0%]
[00:00:07]                                                                                   
[00:00:07] 0% [29 Packages store 0 B] [4 InRelease gpgv 15.9 kB]
[00:00:07]                                                      
[00:00:07] Get:34 http://us.archive.ubuntu.com/ubuntu bionic-updates/restricted Translation-en [86.5 kB]
[00:00:07] 
[00:00:07] 0% [29 Packages store 0 B] [4 InRelease gpgv 15.9 kB] [34 Translation-en 0 B/86.5 kB 0%]
[00:00:07]                                                                                         
[00:00:07] 0% [29 Packages store 0 B] [4 InRelease gpgv 15.9 kB]
[00:00:07]                                                      
[00:00:07] Get:35 http://us.archive.ubuntu.com/ubuntu bionic-updates/universe amd64 Packages [1786 kB]
[00:00:07] 
[00:00:07] 0% [29 Packages store 0 B] [4 InRelease gpgv 15.9 kB] [35 Packages 0 B/1786 kB 0%]
[00:00:07]                                                                                   
[00:00:07] 0% [29 Packages store 0 B] [4 InRelease gpgv 15.9 kB]
[00:00:07]                                                      
[00:00:07] Get:36 http://us.archive.ubuntu.com/ubuntu bionic-updates/universe i386 Packages [1599 kB]
[00:00:07] 
[00:00:07] 0% [29 Packages store 0 B] [4 InRelease gpgv 15.9 kB] [36 Packages 0 B/1599 kB 0%]
[00:00:07]                                                                                   
[00:00:07] 0% [29 Packages store 0 B] [4 InRelease gpgv 15.9 kB]
[00:00:07]                                                      
[00:00:07] Get:37 http://us.archive.ubuntu.com/ubuntu bionic-updates/universe Translation-en [387 kB]
[00:00:07] 
[00:00:07] 0% [29 Packages store 0 B] [4 InRelease gpgv 15.9 kB] [37 Translation-en 0 B/387 kB 0%]
[00:00:07]                                                                                        
[00:00:07] 0% [29 Packages store 0 B] [4 InRelease gpgv 15.9 kB]
[00:00:07]                                                      
[00:00:07] Get:38 http://us.archive.ubuntu.com/ubuntu bionic-updates/multiverse i386 Packages [11.2 kB]
[00:00:07] 
[00:00:07] 0% [29 Packages store 0 B] [4 InRelease gpgv 15.9 kB] [38 Packages 0 B/11.2 kB 0%]
[00:00:07]                                                                                   
[00:00:07] 0% [29 Packages store 0 B] [4 InRelease gpgv 15.9 kB]
[00:00:07]                                                      
[00:00:07] Get:39 http://us.archive.ubuntu.com/ubuntu bionic-updates/multiverse amd64 Packages [24.2 kB]
[00:00:07] 
[00:00:07] 0% [29 Packages store 0 B] [4 InRelease gpgv 15.9 kB] [39 Packages 0 B/24.2 kB 0%]
[00:00:07]                                                                                   
[00:00:07] 0% [29 Packages store 0 B] [4 InRelease gpgv 15.9 kB]
[00:00:07]                                                      
[00:00:07] Get:40 http://us.archive.ubuntu.com/ubuntu bionic-updates/multiverse Translation-en [5980 B]
[00:00:07] 
[00:00:07] 0% [29 Packages store 0 B] [4 InRelease gpgv 15.9 kB] [40 Translation-en 0 B/5980 B 0%]
[00:00:07]                                                                                        
[00:00:08] 0% [29 Packages store 0 B] [4 InRelease gpgv 15.9 kB]
[00:00:08]                                                      
[00:00:08] 0% [29 Packages store 0 B]
[00:00:08] 0% [29 Packages store 0 B] [6 InRelease gpgv 74.6 kB] [Connecting to ppa.launchpad.net (91.189.95.85)]
[00:00:08]                                                                                                       
[00:00:08] Get:41 http://ppa.launchpad.net/rabbitmq/rabbitmq-erlang/ubuntu bionic/main amd64 Packages [8440 B]
[00:00:08] 
[00:00:08]                                                                                                       
[00:00:08] 0% [29 Packages store 0 B] [6 InRelease gpgv 74.6 kB] [41 Packages 5567 B/8440 B 66%]
[00:00:08]                                                                                      
[00:00:08] 0% [29 Packages store 0 B] [6 InRelease gpgv 74.6 kB]
[00:00:08]                                                      
[00:00:08] 0% [6 InRelease gpgv 74.6 kB] [Waiting for headers]
[00:00:08] 0% [30 Packages store 0 B] [6 InRelease gpgv 74.6 kB] [Waiting for headers]
[00:00:08]                                                                            
[00:00:08] Get:42 http://ppa.launchpad.net/rabbitmq/rabbitmq-erlang/ubuntu bionic/main i386 Packages [3284 B]
[00:00:08] 
[00:00:08] 0% [30 Packages store 0 B] [6 InRelease gpgv 74.6 kB] [42 Packages 2672 B/3284 B 81%]
[00:00:08]                                                                                      
[00:00:08] 0% [30 Packages store 0 B] [6 InRelease gpgv 74.6 kB]
[00:00:08]                                                      
[00:00:08] 0% [30 Packages store 0 B]
[00:00:08] 0% [30 Packages store 0 B] [8 InRelease gpgv 64.4 kB] [Waiting for headers]
[00:00:08]                                                                            
[00:00:08] Get:43 http://us.archive.ubuntu.com/ubuntu bionic-backports/main amd64 Packages [10.3 kB]
[00:00:08] 
[00:00:08]                                                                            
[00:00:08] 0% [30 Packages store 0 B] [8 InRelease gpgv 64.4 kB]
[00:00:08]                                                      
[00:00:08] Get:44 http://us.archive.ubuntu.com/ubuntu bionic-backports/main i386 Packages [10.3 kB]
[00:00:08] 
[00:00:08]                                                      
[00:00:08] Get:45 http://us.archive.ubuntu.com/ubuntu bionic-backports/main Translation-en [4824 B]
[00:00:08] 
[00:00:08] 0% [30 Packages store 0 B] [8 InRelease gpgv 64.4 kB] [45 Translation-en 0 B/4824 B 0%]
[00:00:08]                                                                                        
[00:00:08] Get:46 http://us.archive.ubuntu.com/ubuntu bionic-backports/universe i386 Packages [11.3 kB]
[00:00:08] 
[00:00:08]                                                                                        
[00:00:08] Get:47 http://us.archive.ubuntu.com/ubuntu bionic-backports/universe amd64 Packages [11.3 kB]
[00:00:08] 
[00:00:08]                                                                                        
[00:00:08] Get:48 http://us.archive.ubuntu.com/ubuntu bionic-backports/universe Translation-en [5772 B]
[00:00:08] 
[00:00:08]                                                                                        
[00:00:09] 0% [30 Packages store 0 B] [8 InRelease gpgv 64.4 kB]
[00:00:09] 0% [30 Packages store 0 B] [8 InRelease gpgv 64.4 kB]
[00:00:09]                                                      
[00:00:09] 0% [30 Packages store 0 B]
[00:00:09] 0% [30 Packages store 0 B] [11 InRelease gpgv 4003 B] [Waiting for headers]
[00:00:09]                                                                            
[00:00:09] Get:49 https://download.docker.com/linux/ubuntu bionic/stable amd64 Packages [22.5 kB]
[00:00:09] 
[00:00:09] 0% [30 Packages store 0 B] [11 InRelease gpgv 4003 B] [49 Packages 0 B/22.5 kB 0%]
[00:00:09]                                                                                   
[00:00:10] 0% [30 Packages store 0 B] [11 InRelease gpgv 4003 B]
[00:00:10]                                                      
[00:00:10] 0% [11 InRelease gpgv 4003 B]
[00:00:10] 0% [31 Translation-en store 0 B] [11 InRelease gpgv 4003 B]
[00:00:10]                                                            
[00:00:10] 0% [31 Translation-en store 0 B]
[00:00:10] 0% [31 Translation-en store 0 B] [12 InRelease gpgv 10.5 kB]
[00:00:10]                                                             
[00:00:10] Get:50 https://packages.microsoft.com/ubuntu/18.04/prod bionic/main amd64 Packages [237 kB]
[00:00:10] 
[00:00:10] 0% [31 Translation-en store 0 B] [12 InRelease gpgv 10.5 kB] [50 Packages 32.4 kB/237 kB 14%]
[00:00:10]                                                                                              
[00:00:10] 0% [31 Translation-en store 0 B] [12 InRelease gpgv 10.5 kB]
[00:00:10]                                                             
[00:00:10] 0% [12 InRelease gpgv 10.5 kB]
[00:00:11] 0% [32 Packages store 0 B] [12 InRelease gpgv 10.5 kB]
[00:00:11] 0% [32 Packages store 0 B]                                                                                                                                                                                                         1621 kB/s 0s
[00:00:11] 0% [32 Packages store 0 B] [9 InRelease gpgv 88.7 kB] [Waiting for headers]                                                                                                                                                        1621 kB/s 0s
[00:00:11]                                                                                                                                                                                                                                                
[00:00:11] Get:51 https://packages.microsoft.com/ubuntu/18.04/mssql-server-2019 bionic/main armhf Packages [5174 B]
[00:00:11] 
[00:00:11] 0% [32 Packages store 0 B] [9 InRelease gpgv 88.7 kB] [51 Packages 4946 B/5174 B 96%]                                                                                                                                              1621 kB/s 0s
[00:00:11] 0% [32 Packages store 0 B] [9 InRelease gpgv 88.7 kB]                                                                                                                                                                              1621 kB/s 0s
[00:00:11]                                                                                                                                                                                                                                                
[00:00:11] Get:52 https://packages.microsoft.com/ubuntu/18.04/mssql-server-2019 bionic/main amd64 Packages [25.2 kB]
[00:00:11] 
[00:00:11]                                                                                                                                                                                                                                                
[00:00:11] Get:53 https://packages.microsoft.com/ubuntu/18.04/mssql-server-2019 bionic/main arm64 Packages [5174 B]
[00:00:11] 
[00:00:11] 0% [32 Packages store 0 B] [9 InRelease gpgv 88.7 kB]                                                                                                                                                                              1621 kB/s 0s
[00:00:11] 0% [9 InRelease gpgv 88.7 kB]                                                                                                                                                                                                      1621 kB/s 0s
[00:00:11] 0% [33 Packages store 0 B] [9 InRelease gpgv 88.7 kB]                                                                                                                                                                              1621 kB/s 0s
[00:00:11] 0% [9 InRelease gpgv 88.7 kB]                                                                                                                                                                                                      1621 kB/s 0s
[00:00:11] 0% [34 Translation-en store 0 B] [9 InRelease gpgv 88.7 kB]                                                                                                                                                                        1621 kB/s 0s
[00:00:11] 0% [9 InRelease gpgv 88.7 kB]                                                                                                                                                                                                      1621 kB/s 0s
[00:00:11] 0% [35 Packages store 0 B] [9 InRelease gpgv 88.7 kB]                                                                                                                                                                              1621 kB/s 0s
[00:00:11] 0% [35 Packages store 0 B] [9 InRelease gpgv 88.7 kB]                                                                                                                                                                              1621 kB/s 0s
[00:00:11] 0% [35 Packages store 0 B]                                                                                                                                                                                                         1621 kB/s 4s
[00:00:11] 0% [35 Packages store 0 B] [15 InRelease gpgv 3965 B] [Waiting for headers]                                                                                                                                                        1621 kB/s 4s
[00:00:11]                                                                                                                                                                                                                                                
[00:00:11] Get:54 http://us.archive.ubuntu.com/ubuntu bionic-security/main amd64 Packages [2067 kB]
[00:00:11] 
[00:00:12] 0% [35 Packages store 0 B] [15 InRelease gpgv 3965 B] [54 Packages 271 kB/2067 kB 13%]                                                                                                                                             1621 kB/s 3s
[00:00:12] 0% [35 Packages store 0 B] [15 InRelease gpgv 3965 B]                                                                                                                                                                              1621 kB/s 2s
[00:00:12]                                                                                                                                                                                                                                                
[00:00:12] Get:55 http://us.archive.ubuntu.com/ubuntu bionic-security/main i386 Packages [1112 kB]
[00:00:12] 
[00:00:12] 0% [35 Packages store 0 B] [15 InRelease gpgv 3965 B] [55 Packages 235 kB/1112 kB 21%]                                                                                                                                             1621 kB/s 2s
[00:00:12] 0% [35 Packages store 0 B] [15 InRelease gpgv 3965 B]                                                                                                                                                                              1621 kB/s 2s
[00:00:12]                                                                                                                                                                                                                                                
[00:00:12] Get:56 http://us.archive.ubuntu.com/ubuntu bionic-security/main Translation-en [366 kB]
[00:00:12] 
[00:00:12] 0% [35 Packages store 0 B] [15 InRelease gpgv 3965 B] [56 Translation-en 0 B/366 kB 0%]                                                                                                                                            1621 kB/s 2s
[00:00:12] 0% [15 InRelease gpgv 3965 B] [56 Translation-en 0 B/366 kB 0%]                                                                                                                                                                    1621 kB/s 2s
[00:00:12] 0% [36 Packages store 0 B] [15 InRelease gpgv 3965 B] [56 Translation-en 328 kB/366 kB 89%]                                                                                                                                        1621 kB/s 1s
[00:00:12] 0% [36 Packages store 0 B] [15 InRelease gpgv 3965 B]                                                                                                                                                                              1621 kB/s 1s
[00:00:12]                                                                                                                                                                                                                                                
[00:00:12] Get:57 http://us.archive.ubuntu.com/ubuntu bionic-security/restricted i386 Packages [24.5 kB]
[00:00:12] 
[00:00:12] 0% [36 Packages store 0 B] [15 InRelease gpgv 3965 B] [57 Packages 0 B/24.5 kB 0%]                                                                                                                                                 1621 kB/s 1s
[00:00:12] 0% [36 Packages store 0 B] [15 InRelease gpgv 3965 B]                                                                                                                                                                              1621 kB/s 1s
[00:00:12]                                                                                                                                                                                                                                                
[00:00:12] Get:58 http://us.archive.ubuntu.com/ubuntu bionic-security/restricted amd64 Packages [610 kB]
[00:00:12] 
[00:00:12] 0% [36 Packages store 0 B] [15 InRelease gpgv 3965 B] [58 Packages 0 B/610 kB 0%]                                                                                                                                                  1621 kB/s 1s
[00:00:12] 0% [36 Packages store 0 B] [15 InRelease gpgv 3965 B]                                                                                                                                                                              1621 kB/s 1s
[00:00:12]                                                                                                                                                                                                                                                
[00:00:12] Get:59 http://us.archive.ubuntu.com/ubuntu bionic-security/restricted Translation-en [82.8 kB]
[00:00:12] 
[00:00:12] 0% [36 Packages store 0 B] [15 InRelease gpgv 3965 B] [59 Translation-en 0 B/82.8 kB 0%]                                                                                                                                           1621 kB/s 1s
[00:00:12] 0% [36 Packages store 0 B] [15 InRelease gpgv 3965 B]                                                                                                                                                                              1621 kB/s 1s
[00:00:12]                                                                                                                                                                                                                                                
[00:00:12] Get:60 http://us.archive.ubuntu.com/ubuntu bionic-security/universe amd64 Packages [1172 kB]
[00:00:12] 
[00:00:12] 0% [36 Packages store 0 B] [15 InRelease gpgv 3965 B] [60 Packages 0 B/1172 kB 0%]                                                                                                                                                 1621 kB/s 1s
[00:00:12] 0% [36 Packages store 0 B] [15 InRelease gpgv 3965 B]                                                                                                                                                                              1621 kB/s 0s
[00:00:12]                                                                                                                                                                                                                                                
[00:00:12] Get:61 http://us.archive.ubuntu.com/ubuntu bionic-security/universe i386 Packages [1007 kB]
[00:00:12] 
[00:00:12] 0% [36 Packages store 0 B] [15 InRelease gpgv 3965 B] [61 Packages 0 B/1007 kB 0%]                                                                                                                                                 1621 kB/s 0s
[00:00:12] 0% [36 Packages store 0 B] [15 InRelease gpgv 3965 B]                                                                                                                                                                              1621 kB/s 0s
[00:00:12]                                                                                                                                                                                                                                                
[00:00:12] Get:62 http://us.archive.ubuntu.com/ubuntu bionic-security/universe Translation-en [270 kB]
[00:00:12] 
[00:00:12] 0% [36 Packages store 0 B] [15 InRelease gpgv 3965 B] [62 Translation-en 0 B/270 kB 0%]                                                                                                                                            1621 kB/s 0s
[00:00:12] 0% [36 Packages store 0 B] [15 InRelease gpgv 3965 B]                                                                                                                                                                              1621 kB/s 0s
[00:00:12]                                                                                                                                                                                                                                                
[00:00:12] Get:63 http://us.archive.ubuntu.com/ubuntu bionic-security/multiverse amd64 Packages [17.6 kB]
[00:00:12] 
[00:00:12] 0% [36 Packages store 0 B] [15 InRelease gpgv 3965 B] [63 Packages 0 B/17.6 kB 0%]                                                                                                                                                 1621 kB/s 0s
[00:00:12] 0% [36 Packages store 0 B] [15 InRelease gpgv 3965 B]                                                                                                                                                                              1621 kB/s 0s
[00:00:12]                                                                                                                                                                                                                                                
[00:00:12] Get:64 http://us.archive.ubuntu.com/ubuntu bionic-security/multiverse i386 Packages [6012 B]
[00:00:12] 
[00:00:12] 0% [36 Packages store 0 B] [15 InRelease gpgv 3965 B] [64 Packages 0 B/6012 B 0%]                                                                                                                                                  1621 kB/s 0s
[00:00:12] 0% [36 Packages store 0 B] [15 InRelease gpgv 3965 B]                                                                                                                                                                              1621 kB/s 0s
[00:00:12]                                                                                                                                                                                                                                                
[00:00:12] Get:65 http://us.archive.ubuntu.com/ubuntu bionic-security/multiverse Translation-en [3660 B]
[00:00:12] 
[00:00:12] 0% [36 Packages store 0 B] [15 InRelease gpgv 3965 B] [65 Translation-en 0 B/3660 B 0%]                                                                                                                                            1621 kB/s 0s
[00:00:12] 0% [36 Packages store 0 B] [15 InRelease gpgv 3965 B]                                                                                                                                                                              1621 kB/s 0s
[00:00:12] 0% [36 Packages store 0 B]                                                                                                                                                                                                         1621 kB/s 0s
[00:00:12] 0% [36 Packages store 0 B] [18 InRelease gpgv 17.1 kB] [Waiting for headers]                                                                                                                                                       1621 kB/s 0s
[00:00:12]                                                                                                                                                                                                                                                
[00:00:12] Get:66 https://packages.microsoft.com/repos/azure-cli bionic/main amd64 Packages [16.3 kB]
[00:00:12] 
[00:00:12] 0% [36 Packages store 0 B] [18 InRelease gpgv 17.1 kB]                                                                                                                                                                             1621 kB/s 0s
[00:00:12] 0% [18 InRelease gpgv 17.1 kB]                                                                                                                                                                                                     1621 kB/s 0s
[00:00:13] 0% [37 Translation-en store 0 B] [18 InRelease gpgv 17.1 kB]                                                                                                                                                                       1621 kB/s 0s
[00:00:13] 0% [37 Translation-en store 0 B]                                                                                                                                                                                                   1621 kB/s 0s
[00:00:13] 0% [37 Translation-en store 0 B] [19 InRelease gpgv 1811 B]                                                                                                                                                                        1621 kB/s 0s
[00:00:13]                                                                                                                                                                                                                                                
[00:00:13] Get:67 https://dl.yarnpkg.com/debian stable/main i386 Packages [10.5 kB]
[00:00:13] 
[00:00:13] 0% [37 Translation-en store 0 B] [19 InRelease gpgv 1811 B]                                                                                                                                                                        1621 kB/s 0s
[00:00:13]                                                                                                                                                                                                                                                
[00:00:13] Get:68 https://dl.yarnpkg.com/debian stable/main all Packages [10.5 kB]
[00:00:13] 
[00:00:13] 0% [37 Translation-en store 0 B] [19 InRelease gpgv 1811 B] [Waiting for headers]                                                                                                                                                  1621 kB/s 0s
[00:00:13]                                                                                                                                                                                                                                                
[00:00:13] Get:69 https://dl.yarnpkg.com/debian stable/main amd64 Packages [10.5 kB]
[00:00:13] 
[00:00:13] 0% [37 Translation-en store 0 B] [19 InRelease gpgv 1811 B]                                                                                                                                                                        1621 kB/s 0s
[00:00:13] 0% [19 InRelease gpgv 1811 B]                                                                                                                                                                                                      1621 kB/s 0s
[00:00:13] 0% [38 Packages store 0 B] [19 InRelease gpgv 1811 B]                                                                                                                                                                              1621 kB/s 0s
[00:00:13] 0% [19 InRelease gpgv 1811 B]                                                                                                                                                                                                      1621 kB/s 0s
[00:00:13] 0% [39 Packages store 0 B] [19 InRelease gpgv 1811 B]                                                                                                                                                                              1621 kB/s 0s
[00:00:13] 0% [19 InRelease gpgv 1811 B]                                                                                                                                                                                                      1621 kB/s 0s
[00:00:13] 0% [40 Translation-en store 0 B] [19 InRelease gpgv 1811 B]                                                                                                                                                                        1621 kB/s 0s
[00:00:13] 0% [19 InRelease gpgv 1811 B]                                                                                                                                                                                                      1621 kB/s 0s
[00:00:13] 0% [41 Packages store 0 B] [19 InRelease gpgv 1811 B]                                                                                                                                                                              1621 kB/s 0s
[00:00:13] 0% [19 InRelease gpgv 1811 B]                                                                                                                                                                                                      1621 kB/s 0s
[00:00:13] 0% [42 Packages store 0 B] [19 InRelease gpgv 1811 B]                                                                                                                                                                              1621 kB/s 0s
[00:00:13] 0% [19 InRelease gpgv 1811 B]                                                                                                                                                                                                      1621 kB/s 0s
[00:00:13] 0% [43 Packages store 0 B] [19 InRelease gpgv 1811 B]                                                                                                                                                                              1621 kB/s 0s
[00:00:13] 0% [19 InRelease gpgv 1811 B]                                                                                                                                                                                                      1621 kB/s 0s
[00:00:13] 0% [44 Packages store 0 B] [19 InRelease gpgv 1811 B]                                                                                                                                                                              1621 kB/s 0s
[00:00:13] 0% [19 InRelease gpgv 1811 B]                                                                                                                                                                                                      1621 kB/s 0s
[00:00:13] 0% [45 Translation-en store 0 B] [19 InRelease gpgv 1811 B]                                                                                                                                                                        1621 kB/s 0s
[00:00:13] 0% [19 InRelease gpgv 1811 B]                                                                                                                                                                                                      1621 kB/s 0s
[00:00:13] 0% [46 Packages store 0 B] [19 InRelease gpgv 1811 B]                                                                                                                                                                              1621 kB/s 0s
[00:00:13] 0% [19 InRelease gpgv 1811 B]                                                                                                                                                                                                      1621 kB/s 0s
[00:00:13] 0% [47 Packages store 0 B] [19 InRelease gpgv 1811 B]                                                                                                                                                                              1621 kB/s 0s
[00:00:13] 0% [19 InRelease gpgv 1811 B]                                                                                                                                                                                                      1621 kB/s 0s
[00:00:13] 0% [48 Translation-en store 0 B] [19 InRelease gpgv 1811 B]                                                                                                                                                                        1621 kB/s 0s
[00:00:13] 0% [19 InRelease gpgv 1811 B]                                                                                                                                                                                                      1621 kB/s 0s
[00:00:13] 0% [49 Packages store 0 B] [19 InRelease gpgv 1811 B]                                                                                                                                                                              1621 kB/s 0s
[00:00:13] 0% [19 InRelease gpgv 1811 B]                                                                                                                                                                                                      1621 kB/s 0s
[00:00:13] 0% [50 Packages store 0 B] [19 InRelease gpgv 1811 B]                                                                                                                                                                              1621 kB/s 0s
[00:00:13] 0% [19 InRelease gpgv 1811 B]                                                                                                                                                                                                      1621 kB/s 0s
[00:00:13] 0% [51 Packages store 0 B] [19 InRelease gpgv 1811 B]                                                                                                                                                                              1621 kB/s 0s
[00:00:13] 0% [19 InRelease gpgv 1811 B]                                                                                                                                                                                                      1621 kB/s 0s
[00:00:13] 0% [52 Packages store 0 B] [19 InRelease gpgv 1811 B]                                                                                                                                                                              1621 kB/s 0s
[00:00:13] 0% [19 InRelease gpgv 1811 B]                                                                                                                                                                                                      1621 kB/s 0s
[00:00:13] 0% [53 Packages store 0 B] [19 InRelease gpgv 1811 B]                                                                                                                                                                              1621 kB/s 0s
[00:00:13] 0% [19 InRelease gpgv 1811 B]                                                                                                                                                                                                      1621 kB/s 0s
[00:00:13] 0% [54 Packages store 0 B] [19 InRelease gpgv 1811 B]                                                                                                                                                                              1621 kB/s 0s
[00:00:13] 0% [54 Packages store 0 B]                                                                                                                                                                                                         1621 kB/s 0s
[00:00:13] 0% [54 Packages store 0 B] [20 InRelease gpgv 6745 B]                                                                                                                                                                              1621 kB/s 0s
[00:00:13]                                                                                                                                                                                                                                                
[00:00:13] Get:70 https://dl.google.com/linux/chrome/deb stable/main amd64 Packages [1094 B]
[00:00:13] 
[00:00:14] 0% [54 Packages store 0 B] [20 InRelease gpgv 6745 B]                                                                                                                                                                              1621 kB/s 0s
[00:00:14] 0% [54 Packages store 0 B]                                                                                                                                                                                                         1621 kB/s 0s
[00:00:14] 0% [54 Packages store 0 B] [5 InRelease gpgv 5143 B] [Waiting for headers]                                                                                                                                                         1621 kB/s 0s
[00:00:14]                                                                                                                                                                                                                                                
[00:00:14] Get:71 https://packages.cloud.google.com/apt cloud-sdk/main amd64 Packages [219 kB]
[00:00:14] 
[00:00:14] 0% [54 Packages store 0 B] [5 InRelease gpgv 5143 B] [71 Packages 3488 B/219 kB 2%]                                                                                                                                                1621 kB/s 0s
[00:00:14] 0% [54 Packages store 0 B] [5 InRelease gpgv 5143 B]                                                                                                                                                                               1621 kB/s 0s
[00:00:14]                                                                                                                                                                                                                                                
[00:00:14] Get:72 https://packages.cloud.google.com/apt cloud-sdk/main i386 Packages [170 kB]
[00:00:14] 
[00:00:14] 0% [54 Packages store 0 B] [5 InRelease gpgv 5143 B] [72 Packages 19.9 kB/170 kB 12%]                                                                                                                                              1621 kB/s 0s
[00:00:14] 0% [54 Packages store 0 B] [5 InRelease gpgv 5143 B]                                                                                                                                                                               1621 kB/s 0s
[00:00:14] 0% [54 Packages store 0 B]                                                                                                                                                                                                         1621 kB/s 0s
[00:00:14] 0% [54 Packages store 0 B] [16 InRelease gpgv 15.4 kB]                                                                                                                                                                             1621 kB/s 0s
[00:00:14] 0% [16 InRelease gpgv 15.4 kB]                                                                                                                                                                                                     1621 kB/s 0s
[00:00:15] 0% [55 Packages store 0 B] [16 InRelease gpgv 15.4 kB]                                                                                                                                                                             1621 kB/s 0s
[00:00:15] 0% [16 InRelease gpgv 15.4 kB]                                                                                                                                                                                                     1621 kB/s 0s
[00:00:15] 0% [56 Translation-en store 0 B] [16 InRelease gpgv 15.4 kB]                                                                                                                                                                       1621 kB/s 0s
[00:00:15] 0% [56 Translation-en store 0 B]                                                                                                                                                                                                   1621 kB/s 0s
[00:00:15] 0% [56 Translation-en store 0 B] [23 Release.gpg gpgv 5391 B] [Connecting to ppa.launchpad.net (91.189.95.85)]                                                                                                                     1621 kB/s 0s
[00:00:15]                                                                                                                                                                                                                                                
[00:00:15] Get:73 http://ppa.launchpad.net/ubuntu-mozilla-security/ppa/ubuntu bionic/main amd64 Packages [28.6 kB]
[00:00:15] 
[00:00:15] 0% [56 Translation-en store 0 B] [23 Release.gpg gpgv 5391 B] [73 Packages 2670 B/28.6 kB 9%]                                                                                                                                      1621 kB/s 0s
[00:00:15] 0% [56 Translation-en store 0 B] [23 Release.gpg gpgv 5391 B]                                                                                                                                                                      1621 kB/s 0s
[00:00:15] 0% [23 Release.gpg gpgv 5391 B] [Waiting for headers]                                                                                                                                                                              1621 kB/s 0s
[00:00:15] 0% [57 Packages store 0 B] [23 Release.gpg gpgv 5391 B] [Waiting for headers]                                                                                                                                                      1621 kB/s 0s
[00:00:15] 0% [23 Release.gpg gpgv 5391 B] [Waiting for headers]                                                                                                                                                                              1621 kB/s 0s
[00:00:15] 0% [58 Packages store 0 B] [23 Release.gpg gpgv 5391 B] [Waiting for headers]                                                                                                                                                      1621 kB/s 0s
[00:00:15]                                                                                                                                                                                                                                                
[00:00:15] Get:74 http://ppa.launchpad.net/ubuntu-mozilla-security/ppa/ubuntu bionic/main Translation-en [9172 B]
[00:00:15] 
[00:00:15] 0% [58 Packages store 0 B] [23 Release.gpg gpgv 5391 B] [74 Translation-en 2671 B/9172 B 29%]                                                                                                                                      1621 kB/s 0s
[00:00:15] 0% [58 Packages store 0 B] [23 Release.gpg gpgv 5391 B]                                                                                                                                                                            1621 kB/s 0s
[00:00:15] 0% [58 Packages store 0 B]                                                                                                                                                                                                         1621 kB/s 0s
[00:00:15] 0% [58 Packages store 0 B] [10 InRelease gpgv 6818 B] [Waiting for headers]                                                                                                                                                        1621 kB/s 0s
[00:00:15]                                                                                                                                                                                                                                                
[00:00:15] Get:75 https://repo.mongodb.org/apt/ubuntu bionic/mongodb-org/5.0/multiverse amd64 Packages [12.0 kB]
[00:00:15] 
[00:00:15] 0% [58 Packages store 0 B] [10 InRelease gpgv 6818 B] [75 Packages 12.0 kB/12.0 kB 100%]                                                                                                                                           1621 kB/s 0s
[00:00:15] 0% [58 Packages store 0 B] [10 InRelease gpgv 6818 B]                                                                                                                                                                              1621 kB/s 0s
[00:00:15] 0% [10 InRelease gpgv 6818 B]                                                                                                                                                                                                      1621 kB/s 0s
[00:00:15] 0% [59 Translation-en store 0 B] [10 InRelease gpgv 6818 B]                                                                                                                                                                        1621 kB/s 0s
[00:00:15] 0% [10 InRelease gpgv 6818 B]                                                                                                                                                                                                      1621 kB/s 0s
[00:00:16] 0% [60 Packages store 0 B] [10 InRelease gpgv 6818 B]                                                                                                                                                                              1621 kB/s 0s
[00:00:16] 0% [60 Packages store 0 B]                                                                                                                                                                                                         1621 kB/s 0s
[00:00:16] 0% [60 Packages store 0 B] [7 InRelease gpgv 110 kB]                                                                                                                                                                               1621 kB/s 0s
[00:00:16] 0% [7 InRelease gpgv 110 kB]                                                                                                                                                                                                       1621 kB/s 0s
[00:00:16] 0% [61 Packages store 0 B] [7 InRelease gpgv 110 kB]                                                                                                                                                                               1621 kB/s 0s
[00:00:16] 0% [7 InRelease gpgv 110 kB]                                                                                                                                                                                                       1621 kB/s 0s
[00:00:16] 0% [62 Translation-en store 0 B] [7 InRelease gpgv 110 kB]                                                                                                                                                                         1621 kB/s 0s
[00:00:16] 0% [7 InRelease gpgv 110 kB]                                                                                                                                                                                                       1621 kB/s 0s
[00:00:16] 0% [63 Packages store 0 B] [7 InRelease gpgv 110 kB]                                                                                                                                                                               1621 kB/s 0s
[00:00:16] 0% [7 InRelease gpgv 110 kB]                                                                                                                                                                                                       1621 kB/s 0s
[00:00:16] 0% [64 Packages store 0 B] [7 InRelease gpgv 110 kB]                                                                                                                                                                               1621 kB/s 0s
[00:00:16] 0% [7 InRelease gpgv 110 kB]                                                                                                                                                                                                       1621 kB/s 0s
[00:00:16] 0% [65 Translation-en store 0 B] [7 InRelease gpgv 110 kB]                                                                                                                                                                         1621 kB/s 0s
[00:00:16] 0% [7 InRelease gpgv 110 kB]                                                                                                                                                                                                       1621 kB/s 0s
[00:00:16] 0% [66 Packages store 0 B] [7 InRelease gpgv 110 kB]                                                                                                                                                                               1621 kB/s 0s
[00:00:16] 0% [7 InRelease gpgv 110 kB]                                                                                                                                                                                                       1621 kB/s 0s
[00:00:16] 0% [67 Packages store 0 B] [7 InRelease gpgv 110 kB]                                                                                                                                                                               1621 kB/s 0s
[00:00:16] 0% [7 InRelease gpgv 110 kB]                                                                                                                                                                                                       1621 kB/s 0s
[00:00:16] 0% [68 Packages store 0 B] [7 InRelease gpgv 110 kB]                                                                                                                                                                               1621 kB/s 0s
[00:00:16] 0% [7 InRelease gpgv 110 kB]                                                                                                                                                                                                       1621 kB/s 0s
[00:00:16] 0% [69 Packages store 0 B] [7 InRelease gpgv 110 kB]                                                                                                                                                                               1621 kB/s 0s
[00:00:16] 0% [7 InRelease gpgv 110 kB]                                                                                                                                                                                                       1621 kB/s 0s
[00:00:16] 0% [70 Packages store 0 B] [7 InRelease gpgv 110 kB]                                                                                                                                                                               1621 kB/s 0s
[00:00:16] 0% [7 InRelease gpgv 110 kB]                                                                                                                                                                                                       1621 kB/s 0s
[00:00:16] 0% [71 Packages store 0 B] [7 InRelease gpgv 110 kB]                                                                                                                                                                               1621 kB/s 0s
[00:00:16] 0% [7 InRelease gpgv 110 kB]                                                                                                                                                                                                       1621 kB/s 0s
[00:00:16] 0% [72 Packages store 0 B] [7 InRelease gpgv 110 kB]                                                                                                                                                                               1621 kB/s 0s
[00:00:16] 0% [7 InRelease gpgv 110 kB]                                                                                                                                                                                                       1621 kB/s 0s
[00:00:16] 0% [73 Packages store 0 B] [7 InRelease gpgv 110 kB]                                                                                                                                                                               1621 kB/s 0s
[00:00:16] 0% [7 InRelease gpgv 110 kB]                                                                                                                                                                                                       1621 kB/s 0s
[00:00:16] 0% [74 Translation-en store 0 B] [7 InRelease gpgv 110 kB]                                                                                                                                                                         1621 kB/s 0s
[00:00:16] 0% [7 InRelease gpgv 110 kB]                                                                                                                                                                                                       1621 kB/s 0s
[00:00:16] 0% [75 Packages store 0 B] [7 InRelease gpgv 110 kB]                                                                                                                                                                               1621 kB/s 0s
[00:00:17] 0% [7 InRelease gpgv 110 kB]                                                                                                                                                                                                       1621 kB/s 0s
[00:00:17] 0% [Working]                                                                                                                                                                                                                       1621 kB/s 0s
[00:00:17] 0% [14 InRelease gpgv 6822 B] [Waiting for headers]                                                                                                                                                                                1621 kB/s 0s
[00:00:17]                                                                                                                                                                                                                                                
[00:00:17] Get:76 http://apt.postgresql.org/pub/repos/apt bionic-pgdg/main i386 Packages [256 kB]
[00:00:17] 
[00:00:17] 0% [14 InRelease gpgv 6822 B] [76 Packages 5541 B/256 kB 2%]                                                                                                                                                                       1200 kB/s 0s
[00:00:17] 0% [76 Packages 14.2 kB/256 kB 6%]                                                                                                                                                                                                 1200 kB/s 0s
[00:00:17] 0% [21 InRelease gpgv 6819 B] [76 Packages 14.2 kB/256 kB 6%]                                                                                                                                                                      1200 kB/s 0s
[00:00:17] 0% [76 Packages 101 kB/256 kB 40%]                                                                                                                                                                                                 1200 kB/s 0s
[00:00:17] 0% [24 InRelease gpgv 20.8 kB] [76 Packages 101 kB/256 kB 40%]                                                                                                                                                                     1200 kB/s 0s
[00:00:17] 0% [24 InRelease gpgv 20.8 kB]                                                                                                                                                                                                     1200 kB/s 0s
[00:00:17] 0% [76 Packages store 0 B] [24 InRelease gpgv 20.8 kB]                                                                                                                                                                             1200 kB/s 0s
[00:00:17] 0% [76 Packages store 0 B] [Waiting for headers]                                                                                                                                                                                   1200 kB/s 0s
[00:00:17] 0% [76 Packages store 0 B] [26 InRelease gpgv 20.8 kB] [Waiting for headers]                                                                                                                                                       1200 kB/s 0s
[00:00:17]                                                                                                                                                                                                                                                
[00:00:17] Get:77 http://apt.postgresql.org/pub/repos/apt bionic-pgdg/main amd64 Packages [257 kB]
[00:00:17] 
[00:00:17] 0% [76 Packages store 0 B] [26 InRelease gpgv 20.8 kB] [77 Packages 223 kB/257 kB 87%] [Connecting to ppa.launchpad.net (91.189.95.85)]                                                                                            1200 kB/s 0s
[00:00:17] 0% [76 Packages store 0 B] [26 InRelease gpgv 20.8 kB] [Connecting to ppa.launchpad.net (91.189.95.85)]                                                                                                                            1200 kB/s 0s
[00:00:17]                                                                                                                                                                                                                                                
[00:00:17] Get:78 http://ppa.launchpad.net/git-core/ppa/ubuntu bionic/main i386 Packages [3016 B]
[00:00:17] 
[00:00:17] 0% [76 Packages store 0 B] [26 InRelease gpgv 20.8 kB] [78 Packages 2672 B/3016 B 89%]                                                                                                                                             1200 kB/s 0s
[00:00:18] 0% [76 Packages store 0 B] [26 InRelease gpgv 20.8 kB]                                                                                                                                                                             1200 kB/s 0s
[00:00:18] 0% [26 InRelease gpgv 20.8 kB] [Connecting to ppa.launchpad.net (91.189.95.85)]                                                                                                                                                    1200 kB/s 0s
[00:00:18] 0% [77 Packages store 0 B] [26 InRelease gpgv 20.8 kB] [Connecting to ppa.launchpad.net (91.189.95.85)]                                                                                                                            1200 kB/s 0s
[00:00:18]                                                                                                                                                                                                                                                
[00:00:18] Get:79 http://ppa.launchpad.net/git-core/ppa/ubuntu bionic/main amd64 Packages [3020 B]
[00:00:18] 
[00:00:18] 0% [77 Packages store 0 B] [26 InRelease gpgv 20.8 kB] [79 Packages 2672 B/3020 B 88%]                                                                                                                                             1200 kB/s 0s
[00:00:18] 0% [77 Packages store 0 B] [26 InRelease gpgv 20.8 kB]                                                                                                                                                                             1200 kB/s 0s
[00:00:18] 0% [26 InRelease gpgv 20.8 kB]                                                                                                                                                                                                     1200 kB/s 0s
[00:00:18] 0% [78 Packages store 0 B] [26 InRelease gpgv 20.8 kB]                                                                                                                                                                             1200 kB/s 0s
[00:00:18] 0% [26 InRelease gpgv 20.8 kB]                                                                                                                                                                                                     1200 kB/s 0s
[00:00:18] 0% [79 Packages store 0 B] [26 InRelease gpgv 20.8 kB]                                                                                                                                                                             1200 kB/s 0s
[00:00:18] 0% [26 InRelease gpgv 20.8 kB]                                                                                                                                                                                                     1200 kB/s 0s
[00:00:18] 0% [Working]                                                                                                                                                                                                                       1200 kB/s 0s
[00:00:18] 0% [17 InRelease gpgv 25.0 kB]                                                                                                                                                                                                     1200 kB/s 0s
[00:00:18] 0% [Working]                                                                                                                                                                                                                       1200 kB/s 0s
[00:00:18] 0% [28 InRelease gpgv 20.8 kB] [Connecting to packagecloud.io (52.9.225.242)]                                                                                                                                                      1200 kB/s 0s
[00:00:18] 0% [Waiting for headers]                                                                                                                                                                                                           1200 kB/s 0s
[00:00:18] 0% [25 InRelease gpgv 24.4 kB] [Waiting for headers]                                                                                                                                                                               1200 kB/s 0s
[00:00:19] 0% [25 InRelease gpgv 24.4 kB]                                                                                                                                                                                                     1200 kB/s 0s
[00:00:19]                                                                                                                                                                                                                                                
[00:00:19] Get:80 https://packagecloud.io/rabbitmq/rabbitmq-server/ubuntu bionic/main i386 Packages [12.8 kB]
[00:00:19] 
[00:00:19] 0% [25 InRelease gpgv 24.4 kB] [Connected to packagecloud.io (52.9.225.242)]                                                                                                                                                       1200 kB/s 0s
[00:00:19] 0% [80 Packages store 0 B] [25 InRelease gpgv 24.4 kB] [Connected to packagecloud.io (52.9.225.242)]                                                                                                                               1200 kB/s 0s
[00:00:19] 0% [25 InRelease gpgv 24.4 kB] [Connected to packagecloud.io (52.9.225.242)]                                                                                                                                                       1200 kB/s 0s
[00:00:19] 100% [Connected to packagecloud.io (52.9.225.242)]                                                                                                                                                                                 1200 kB/s 0s
[00:00:19] 100% [Working]                                                                                                                                                                                                                     1200 kB/s 0s
[00:00:19]                                                                                                                                                                                                                                                
[00:00:19] Get:81 https://packagecloud.io/rabbitmq/rabbitmq-server/ubuntu bionic/main amd64 Packages [12.8 kB]
[00:00:19] 
[00:00:19] 100% [81 Packages 0 B/12.8 kB 0%] [Connected to packagecloud.io (52.9.225.242)]                                                                                                                                                    1200 kB/s 0s
[00:00:19] 100% [Connected to packagecloud.io (52.9.225.242)]                                                                                                                                                                                 1200 kB/s 0s
[00:00:19] 100% [81 Packages store 0 B] [Connected to packagecloud.io (52.9.225.242)]                                                                                                                                                         1200 kB/s 0s
[00:00:19] 100% [Connected to packagecloud.io (52.9.225.242)]                                                                                                                                                                                 1200 kB/s 0s
[00:00:19] 100% [Working]                                                                                                                                                                                                                     1200 kB/s 0s
[00:00:19]                                                                                                                                                                                                                                                
[00:00:19] Get:82 https://packagecloud.io/github/git-lfs/ubuntu bionic/main amd64 Packages [5169 B]
[00:00:19] 
[00:00:19] 100% [Waiting for headers]                                                                                                                                                                                                         1200 kB/s 0s
[00:00:19] 100% [82 Packages store 0 B] [Waiting for headers]                                                                                                                                                                                 1200 kB/s 0s
[00:00:20] 100% [Waiting for headers]                                                                                                                                                                                                         1200 kB/s 0s
[00:00:20] 100% [Working]                                                                                                                                                                                                                     1200 kB/s 0s
[00:00:20]                                                                                                                                                                                                                                                
[00:00:20] Get:83 https://packagecloud.io/github/git-lfs/ubuntu bionic/main i386 Packages [5092 B]
[00:00:20] 
[00:00:20] 100% [Working]                                                                                                                                                                                                                     1200 kB/s 0s
[00:00:20] 100% [83 Packages store 0 B]                                                                                                                                                                                                       1200 kB/s 0s
[00:00:20] 100% [Working]                                                                                                                                                                                                                     1200 kB/s 0s
[00:00:20]                                                                                                                                                                                                                                                
[00:00:20] Fetched 17.6 MB in 15s (1157 kB/s)
[00:00:33] 
[00:00:33] Reading package lists... 0%

[00:00:33] Reading package lists... 0%

[00:00:33] Reading package lists... 0%

[00:00:33] Reading package lists... 2%

[00:00:33] Reading package lists... 2%

[00:00:33] Reading package lists... 4%

[00:00:33] Reading package lists... 4%

[00:00:33] Reading package lists... 5%

[00:00:33] Reading package lists... 5%

[00:00:33] Reading package lists... 5%

[00:00:33] Reading package lists... 5%

[00:00:33] Reading package lists... 5%

[00:00:33] Reading package lists... 5%

[00:00:33] Reading package lists... 5%

[00:00:34] Reading package lists... 5%

[00:00:34] Reading package lists... 14%

[00:00:34] Reading package lists... 24%

[00:00:35] Reading package lists... 24%

[00:00:35] Reading package lists... 27%

[00:00:35] Reading package lists... 43%

[00:00:35] Reading package lists... 43%

[00:00:36] Reading package lists... 46%

[00:00:36] Reading package lists... 54%

[00:00:36] Reading package lists... 54%

[00:00:36] Reading package lists... 54%

[00:00:36] Reading package lists... 54%

[00:00:36] Reading package lists... 54%

[00:00:36] Reading package lists... 54%

[00:00:36] Reading package lists... 54%

[00:00:36] Reading package lists... 54%

[00:00:36] Reading package lists... 59%

[00:00:36] Reading package lists... 59%

[00:00:36] Reading package lists... 62%

[00:00:36] Reading package lists... 62%

[00:00:36] Reading package lists... 66%

[00:00:36] Reading package lists... 66%

[00:00:36] Reading package lists... 67%

[00:00:36] Reading package lists... 67%

[00:00:36] Reading package lists... 67%

[00:00:36] Reading package lists... 67%

[00:00:36] Reading package lists... 67%

[00:00:36] Reading package lists... 68%

[00:00:36] Reading package lists... 68%

[00:00:36] Reading package lists... 72%

[00:00:36] Reading package lists... 72%

[00:00:36] Reading package lists... 75%

[00:00:36] Reading package lists... 75%

[00:00:36] Reading package lists... 77%

[00:00:36] Reading package lists... 77%

[00:00:36] Reading package lists... 77%

[00:00:36] Reading package lists... 77%

[00:00:36] Reading package lists... 77%

[00:00:36] Reading package lists... 77%

[00:00:36] Reading package lists... 77%

[00:00:36] Reading package lists... 77%

[00:00:36] Reading package lists... 77%

[00:00:36] Reading package lists... 77%

[00:00:36] Reading package lists... 77%

[00:00:36] Reading package lists... 77%

[00:00:36] Reading package lists... 77%

[00:00:36] Reading package lists... 77%

[00:00:36] Reading package lists... 77%

[00:00:36] Reading package lists... 77%

[00:00:36] Reading package lists... 77%

[00:00:36] Reading package lists... 77%

[00:00:36] Reading package lists... 77%

[00:00:37] Reading package lists... 77%

[00:00:37] Reading package lists... 81%

[00:00:37] Reading package lists... 81%

[00:00:37] Reading package lists... 84%

[00:00:37] Reading package lists... 84%

[00:00:37] Reading package lists... 87%

[00:00:37] Reading package lists... 87%

[00:00:37] Reading package lists... 88%

[00:00:37] Reading package lists... 88%

[00:00:37] Reading package lists... 88%

[00:00:37] Reading package lists... 88%

[00:00:37] Reading package lists... 89%

[00:00:37] Reading package lists... 89%

[00:00:37] Reading package lists... 91%

[00:00:37] Reading package lists... 91%

[00:00:37] Reading package lists... 94%

[00:00:37] Reading package lists... 94%

[00:00:37] Reading package lists... 94%

[00:00:37] Reading package lists... 95%

[00:00:37] Reading package lists... 95%

[00:00:37] Reading package lists... 95%

[00:00:37] Reading package lists... 95%

[00:00:37] Reading package lists... 95%

[00:00:37] Reading package lists... 95%

[00:00:37] Reading package lists... 95%

[00:00:37] Reading package lists... 95%

[00:00:37] Reading package lists... 95%

[00:00:37] Reading package lists... 95%

[00:00:37] Reading package lists... 95%

[00:00:37] Reading package lists... 95%

[00:00:37] Reading package lists... 95%

[00:00:37] Reading package lists... 95%

[00:00:37] Reading package lists... 95%

[00:00:37] Reading package lists... 95%

[00:00:37] Reading package lists... 95%

[00:00:37] Reading package lists... 95%

[00:00:37] Reading package lists... 95%

[00:00:37] Reading package lists... 95%

[00:00:37] Reading package lists... 95%

[00:00:37] Reading package lists... 95%

[00:00:37] Reading package lists... 95%

[00:00:37] Reading package lists... 95%

[00:00:37] Reading package lists... 95%

[00:00:37] Reading package lists... 95%

[00:00:37] Reading package lists... 96%

[00:00:37] Reading package lists... 96%

[00:00:37] Reading package lists... 97%

[00:00:37] Reading package lists... 97%

[00:00:37] Reading package lists... 97%

[00:00:37] Reading package lists... 97%

[00:00:37] Reading package lists... 97%

[00:00:37] Reading package lists... 97%

[00:00:37] Reading package lists... 97%

[00:00:37] Reading package lists... 97%

[00:00:37] Reading package lists... 97%

[00:00:37] Reading package lists... 97%

[00:00:37] Reading package lists... 97%

[00:00:37] Reading package lists... 97%

[00:00:37] Reading package lists... 97%

[00:00:37] Reading package lists... 97%

[00:00:37] Reading package lists... 97%

[00:00:37] Reading package lists... 97%

[00:00:37] Reading package lists... 97%

[00:00:37] Reading package lists... 97%

[00:00:37] Reading package lists... 97%

[00:00:37] Reading package lists... 97%

[00:00:37] Reading package lists... 97%

[00:00:37] Reading package lists... 97%

[00:00:37] Reading package lists... 97%

[00:00:37] Reading package lists... 97%

[00:00:37] Reading package lists... 97%

[00:00:37] Reading package lists... 97%

[00:00:37] Reading package lists... 97%

[00:00:37] Reading package lists... 97%

[00:00:37] Reading package lists... 97%

[00:00:37] Reading package lists... 97%

[00:00:37] Reading package lists... 97%

[00:00:37] Reading package lists... 97%

[00:00:37] Reading package lists... 97%

[00:00:37] Reading package lists... 97%

[00:00:37] Reading package lists... 97%

[00:00:37] Reading package lists... 97%

[00:00:37] Reading package lists... 97%

[00:00:37] Reading package lists... 97%

[00:00:37] Reading package lists... 97%

[00:00:37] Reading package lists... 97%

[00:00:37] Reading package lists... 97%

[00:00:37] Reading package lists... 97%

[00:00:37] Reading package lists... 97%

[00:00:37] Reading package lists... 97%

[00:00:37] Reading package lists... 97%

[00:00:37] Reading package lists... 97%

[00:00:37] Reading package lists... 97%

[00:00:37] Reading package lists... 97%

[00:00:37] Reading package lists... 98%

[00:00:37] Reading package lists... 98%

[00:00:37] Reading package lists... 99%

[00:00:37] Reading package lists... 99%

[00:00:37] Reading package lists... 99%

[00:00:37] Reading package lists... 99%

[00:00:37] Reading package lists... 99%

[00:00:37] Reading package lists... 99%

[00:00:37] Reading package lists... 99%

[00:00:37] Reading package lists... 99%

[00:00:37] Reading package lists... 99%

[00:00:37] Reading package lists... 99%

[00:00:37] Reading package lists... 99%

[00:00:37] Reading package lists... 99%

[00:00:37] Reading package lists... 99%

[00:00:37] Reading package lists... 99%

[00:00:37] Reading package lists... Done

[00:00:37] N: Skipping acquire of configured file 'contrib/binary-i386/Packages' as repository 'http://download.virtualbox.org/virtualbox/debian bionic InRelease' doesn't support architecture 'i386'
[00:00:38] sudo apt-get install python3-pip -y
[00:00:38] 
[00:00:38] Reading package lists... 0%

[00:00:38] Reading package lists... 100%

[00:00:38] Reading package lists... Done

[00:00:38] 
[00:00:38] Building dependency tree... 0%

[00:00:38] Building dependency tree... 0%

[00:00:38] Building dependency tree... 50%

[00:00:39] Building dependency tree... 50%

[00:00:39] Building dependency tree... 93%

[00:00:39] Building dependency tree       

[00:00:39] 
[00:00:39] Reading state information... 0%

[00:00:39] Reading state information... 0%

[00:00:39] Reading state information... Done

[00:00:40] The following additional packages will be installed:
[00:00:40]   dh-python libpython3-dev libpython3.6 libpython3.6-dev libpython3.6-minimal libpython3.6-stdlib python-pip-whl python3-crypto python3-dev python3-keyring python3-keyrings.alt python3-secretstorage python3-setuptools python3-wheel
[00:00:40]   python3-xdg python3.6 python3.6-dev python3.6-minimal
[00:00:40] Suggested packages:
[00:00:40]   python-crypto-doc gnome-keyring libkf5wallet-bin gir1.2-gnomekeyring-1.0 python-secretstorage-doc python-setuptools-doc python3.6-venv python3.6-doc
[00:00:41] The following NEW packages will be installed:
[00:00:41]   dh-python libpython3-dev libpython3.6-dev python-pip-whl python3-crypto python3-dev python3-keyring python3-keyrings.alt python3-pip python3-secretstorage python3-setuptools python3-wheel python3-xdg python3.6-dev
[00:00:41] The following packages will be upgraded:
[00:00:41]   libpython3.6 libpython3.6-minimal libpython3.6-stdlib python3.6 python3.6-minimal
[00:00:41] 5 upgraded, 14 newly installed, 0 to remove and 149 not upgraded.
[00:00:41] Need to get 53.3 MB of archives.
[00:00:41] After this operation, 83.0 MB of additional disk space will be used.
[00:00:41] 
[00:00:41] 0% [Working]
[00:00:41]             
[00:00:41] Get:1 http://us.archive.ubuntu.com/ubuntu bionic-updates/main amd64 libpython3.6 amd64 3.6.9-1~18.04ubuntu1.6 [1414 kB]
[00:00:41] 
[00:00:42] 0% [1 libpython3.6 0 B/1414 kB 0%]
[00:00:42]                                   
[00:00:42] 3% [Working]
[00:00:42]             
[00:00:42] Get:2 http://us.archive.ubuntu.com/ubuntu bionic-updates/main amd64 python3.6 amd64 3.6.9-1~18.04ubuntu1.6 [203 kB]
[00:00:42] 
[00:00:42] 3% [2 python3.6 27.3 kB/203 kB 13%]
[00:00:42]                                    
[00:00:42] 5% [Working]
[00:00:42]             
[00:00:42] Get:3 http://us.archive.ubuntu.com/ubuntu bionic-updates/main amd64 libpython3.6-stdlib amd64 3.6.9-1~18.04ubuntu1.6 [1712 kB]
[00:00:42] 
[00:00:42] 5% [3 libpython3.6-stdlib 20.8 kB/1712 kB 1%]
[00:00:42]                                              
[00:00:42] 8% [Working]
[00:00:42]             
[00:00:42] Get:4 http://us.archive.ubuntu.com/ubuntu bionic-updates/main amd64 python3.6-minimal amd64 3.6.9-1~18.04ubuntu1.6 [1609 kB]
[00:00:42] 
[00:00:42] 8% [4 python3.6-minimal 0 B/1609 kB 0%]
[00:00:42]                                        
[00:00:42] 12% [Working]
[00:00:42]              
[00:00:42] Get:5 http://us.archive.ubuntu.com/ubuntu bionic-updates/main amd64 libpython3.6-minimal amd64 3.6.9-1~18.04ubuntu1.6 [534 kB]
[00:00:42] 
[00:00:42] 12% [5 libpython3.6-minimal 0 B/534 kB 0%]
[00:00:42]                                           
[00:00:42] 13% [Working]
[00:00:42]              
[00:00:42] Get:6 http://us.archive.ubuntu.com/ubuntu bionic/main amd64 dh-python all 3.20180325ubuntu2 [89.2 kB]
[00:00:42] 
[00:00:42] 13% [6 dh-python 0 B/89.2 kB 0%]
[00:00:42]                                 
[00:00:42] 15% [Working]
[00:00:42]              
[00:00:42] Get:7 http://us.archive.ubuntu.com/ubuntu bionic-updates/main amd64 libpython3.6-dev amd64 3.6.9-1~18.04ubuntu1.6 [44.9 MB]
[00:00:42] 
[00:00:42] 15% [7 libpython3.6-dev 0 B/44.9 MB 0%]
[00:00:43] 33% [7 libpython3.6-dev 12.5 MB/44.9 MB 28%]
[00:00:43] 53% [7 libpython3.6-dev 25.6 MB/44.9 MB 57%]
[00:00:44] 74% [7 libpython3.6-dev 39.3 MB/44.9 MB 88%]
[00:00:44]                                             
[00:00:44] 83% [Working]
[00:00:44]              
[00:00:44] Get:8 http://us.archive.ubuntu.com/ubuntu bionic-updates/main amd64 libpython3-dev amd64 3.6.7-1~18.04 [7328 B]
[00:00:44] 
[00:00:44] 83% [8 libpython3-dev 7328 B/7328 B 100%]
[00:00:44]                                          
[00:00:44] 84% [Working]
[00:00:44]              
[00:00:44] Get:9 http://us.archive.ubuntu.com/ubuntu bionic-updates/universe amd64 python-pip-whl all 9.0.1-2.3~ubuntu1.18.04.5 [1653 kB]
[00:00:44] 
[00:00:44] 84% [9 python-pip-whl 4096 B/1653 kB 0%]
[00:00:44]                                         
[00:00:44] 88% [Working]
[00:00:44]              
[00:00:44] Get:10 http://us.archive.ubuntu.com/ubuntu bionic/main amd64 python3-crypto amd64 2.6.1-8ubuntu2 [244 kB]
[00:00:44] 
[00:00:44] 88% [10 python3-crypto 16.4 kB/244 kB 7%]
[00:00:44]                                          
[00:00:44] 89% [Working]
[00:00:44]              
[00:00:44] Get:11 http://us.archive.ubuntu.com/ubuntu bionic-updates/main amd64 python3.6-dev amd64 3.6.9-1~18.04ubuntu1.6 [508 kB]
[00:00:44] 
[00:00:44] 89% [11 python3.6-dev 27.2 kB/508 kB 5%]
[00:00:44]                                         
[00:00:44] 91% [Working]
[00:00:44]              
[00:00:44] Get:12 http://us.archive.ubuntu.com/ubuntu bionic-updates/main amd64 python3-dev amd64 3.6.7-1~18.04 [1288 B]
[00:00:44] 
[00:00:44] 91% [12 python3-dev 1288 B/1288 B 100%]
[00:00:44]                                        
[00:00:44] 92% [Working]
[00:00:44]              
[00:00:44] Get:13 http://us.archive.ubuntu.com/ubuntu bionic/main amd64 python3-secretstorage all 2.3.1-2 [12.1 kB]
[00:00:44] 
[00:00:44] 92% [13 python3-secretstorage 12.1 kB/12.1 kB 100%]
[00:00:44]                                                    
[00:00:44] 93% [Waiting for headers]
[00:00:44]                          
[00:00:44] Get:14 http://us.archive.ubuntu.com/ubuntu bionic/main amd64 python3-keyring all 10.6.0-1 [26.7 kB]
[00:00:44] 
[00:00:44] 93% [14 python3-keyring 26.7 kB/26.7 kB 100%]
[00:00:44]                                              
[00:00:44] 94% [Working]
[00:00:44]              
[00:00:44] Get:15 http://us.archive.ubuntu.com/ubuntu bionic/main amd64 python3-keyrings.alt all 3.0-1 [16.6 kB]
[00:00:44] 
[00:00:44] 94% [15 python3-keyrings.alt 16.6 kB/16.6 kB 100%]
[00:00:44]                                                   
[00:00:44] 95% [Working]
[00:00:44]              
[00:00:44] Get:16 http://us.archive.ubuntu.com/ubuntu bionic-updates/universe amd64 python3-pip all 9.0.1-2.3~ubuntu1.18.04.5 [114 kB]
[00:00:44] 
[00:00:44] 95% [16 python3-pip 41.0 kB/114 kB 36%]
[00:00:44]                                        
[00:00:44] 96% [Working]
[00:00:44]              
[00:00:44] Get:17 http://us.archive.ubuntu.com/ubuntu bionic/main amd64 python3-setuptools all 39.0.1-2 [248 kB]
[00:00:44] 
[00:00:44] 96% [17 python3-setuptools 41.0 kB/248 kB 17%]
[00:00:44]                                               
[00:00:44] 98% [Working]
[00:00:44]              
[00:00:44] Get:18 http://us.archive.ubuntu.com/ubuntu bionic/universe amd64 python3-wheel all 0.30.0-0.2 [36.5 kB]
[00:00:44] 
[00:00:44] 98% [18 python3-wheel 16.8 kB/36.5 kB 46%]
[00:00:44]                                           
[00:00:44] 99% [Working]
[00:00:44]              
[00:00:44] Get:19 http://us.archive.ubuntu.com/ubuntu bionic-updates/main amd64 python3-xdg all 0.25-4ubuntu1.1 [31.3 kB]
[00:00:44] 
[00:00:44] 99% [19 python3-xdg 31.3 kB/31.3 kB 100%]
[00:00:44]                                          
[00:00:44] 100% [Working]
[00:00:44]               
[00:00:44] Fetched 53.3 MB in 2s (21.8 MB/s)
[00:00:45] (Reading database ... 
[00:00:45] (Reading database ... 5%
[00:00:45] (Reading database ... 10%
[00:00:45] (Reading database ... 15%
[00:00:45] (Reading database ... 20%
[00:00:45] (Reading database ... 25%
[00:00:45] (Reading database ... 30%
[00:00:45] (Reading database ... 35%
[00:00:45] (Reading database ... 40%
[00:00:45] (Reading database ... 45%
[00:00:45] (Reading database ... 50%
[00:00:46] (Reading database ... 55%
[00:00:46] (Reading database ... 60%
[00:00:46] (Reading database ... 65%
[00:00:46] (Reading database ... 70%
[00:00:46] (Reading database ... 75%
[00:00:46] (Reading database ... 80%
[00:00:46] (Reading database ... 85%
[00:00:46] (Reading database ... 90%
[00:00:46] (Reading database ... 95%
[00:00:46] (Reading database ... 100%
[00:00:46] (Reading database ... 317650 files and directories currently installed.)

[00:00:46] Preparing to unpack .../00-libpython3.6_3.6.9-1~18.04ubuntu1.6_amd64.deb ...

[00:00:47] Unpacking libpython3.6:amd64 (3.6.9-1~18.04ubuntu1.6) over (3.6.9-1~18.04ubuntu1.4) ...

[00:00:47] Preparing to unpack .../01-python3.6_3.6.9-1~18.04ubuntu1.6_amd64.deb ...

[00:00:47] Unpacking python3.6 (3.6.9-1~18.04ubuntu1.6) over (3.6.9-1~18.04ubuntu1.4) ...

[00:00:47] Preparing to unpack .../02-libpython3.6-stdlib_3.6.9-1~18.04ubuntu1.6_amd64.deb ...

[00:00:47] Unpacking libpython3.6-stdlib:amd64 (3.6.9-1~18.04ubuntu1.6) over (3.6.9-1~18.04ubuntu1.4) ...

[00:00:48] Preparing to unpack .../03-python3.6-minimal_3.6.9-1~18.04ubuntu1.6_amd64.deb ...

[00:00:48] Unpacking python3.6-minimal (3.6.9-1~18.04ubuntu1.6) over (3.6.9-1~18.04ubuntu1.4) ...

[00:00:49] Preparing to unpack .../04-libpython3.6-minimal_3.6.9-1~18.04ubuntu1.6_amd64.deb ...

[00:00:49] Unpacking libpython3.6-minimal:amd64 (3.6.9-1~18.04ubuntu1.6) over (3.6.9-1~18.04ubuntu1.4) ...

[00:00:49] Selecting previously unselected package dh-python.

[00:00:50] Preparing to unpack .../05-dh-python_3.20180325ubuntu2_all.deb ...

[00:00:50] Unpacking dh-python (3.20180325ubuntu2) ...

[00:00:50] Selecting previously unselected package libpython3.6-dev:amd64.

[00:00:50] Preparing to unpack .../06-libpython3.6-dev_3.6.9-1~18.04ubuntu1.6_amd64.deb ...

[00:00:50] Unpacking libpython3.6-dev:amd64 (3.6.9-1~18.04ubuntu1.6) ...

[00:00:55] Selecting previously unselected package libpython3-dev:amd64.

[00:00:55] Preparing to unpack .../07-libpython3-dev_3.6.7-1~18.04_amd64.deb ...

[00:00:55] Unpacking libpython3-dev:amd64 (3.6.7-1~18.04) ...

[00:00:55] Selecting previously unselected package python-pip-whl.

[00:00:56] Preparing to unpack .../08-python-pip-whl_9.0.1-2.3~ubuntu1.18.04.5_all.deb ...

[00:00:56] Unpacking python-pip-whl (9.0.1-2.3~ubuntu1.18.04.5) ...

[00:00:56] Selecting previously unselected package python3-crypto.

[00:00:56] Preparing to unpack .../09-python3-crypto_2.6.1-8ubuntu2_amd64.deb ...

[00:00:56] Unpacking python3-crypto (2.6.1-8ubuntu2) ...

[00:00:56] Selecting previously unselected package python3.6-dev.

[00:00:56] Preparing to unpack .../10-python3.6-dev_3.6.9-1~18.04ubuntu1.6_amd64.deb ...

[00:00:56] Unpacking python3.6-dev (3.6.9-1~18.04ubuntu1.6) ...

[00:00:56] Selecting previously unselected package python3-dev.

[00:00:56] Preparing to unpack .../11-python3-dev_3.6.7-1~18.04_amd64.deb ...

[00:00:56] Unpacking python3-dev (3.6.7-1~18.04) ...

[00:00:56] Selecting previously unselected package python3-secretstorage.

[00:00:56] Preparing to unpack .../12-python3-secretstorage_2.3.1-2_all.deb ...

[00:00:56] Unpacking python3-secretstorage (2.3.1-2) ...

[00:00:57] Selecting previously unselected package python3-keyring.

[00:00:57] Preparing to unpack .../13-python3-keyring_10.6.0-1_all.deb ...

[00:00:57] Unpacking python3-keyring (10.6.0-1) ...

[00:00:57] Selecting previously unselected package python3-keyrings.alt.

[00:00:57] Preparing to unpack .../14-python3-keyrings.alt_3.0-1_all.deb ...

[00:00:57] Unpacking python3-keyrings.alt (3.0-1) ...

[00:00:57] Selecting previously unselected package python3-pip.

[00:00:57] Preparing to unpack .../15-python3-pip_9.0.1-2.3~ubuntu1.18.04.5_all.deb ...

[00:00:57] Unpacking python3-pip (9.0.1-2.3~ubuntu1.18.04.5) ...

[00:00:57] Selecting previously unselected package python3-setuptools.

[00:00:57] Preparing to unpack .../16-python3-setuptools_39.0.1-2_all.deb ...

[00:00:57] Unpacking python3-setuptools (39.0.1-2) ...

[00:00:57] Selecting previously unselected package python3-wheel.

[00:00:57] Preparing to unpack .../17-python3-wheel_0.30.0-0.2_all.deb ...

[00:00:58] Unpacking python3-wheel (0.30.0-0.2) ...

[00:00:58] Selecting previously unselected package python3-xdg.

[00:00:58] Preparing to unpack .../18-python3-xdg_0.25-4ubuntu1.1_all.deb ...

[00:00:58] Unpacking python3-xdg (0.25-4ubuntu1.1) ...

[00:00:58] Setting up python-pip-whl (9.0.1-2.3~ubuntu1.18.04.5) ...

[00:00:58] Setting up python3-crypto (2.6.1-8ubuntu2) ...

[00:00:59] Setting up python3-xdg (0.25-4ubuntu1.1) ...

[00:00:59] Setting up python3-keyrings.alt (3.0-1) ...

[00:01:00] Setting up python3-wheel (0.30.0-0.2) ...

[00:01:00] Setting up libpython3.6-minimal:amd64 (3.6.9-1~18.04ubuntu1.6) ...

[00:01:00] Setting up python3-pip (9.0.1-2.3~ubuntu1.18.04.5) ...

[00:01:00] Setting up python3-setuptools (39.0.1-2) ...

[00:01:01] Setting up python3-secretstorage (2.3.1-2) ...

[00:01:01] Setting up dh-python (3.20180325ubuntu2) ...

[00:01:02] Setting up libpython3.6-stdlib:amd64 (3.6.9-1~18.04ubuntu1.6) ...

[00:01:02] Setting up python3-keyring (10.6.0-1) ...

[00:01:02] Setting up python3.6-minimal (3.6.9-1~18.04ubuntu1.6) ...

[00:01:03] Setting up libpython3.6:amd64 (3.6.9-1~18.04ubuntu1.6) ...

[00:01:03] Setting up python3.6 (3.6.9-1~18.04ubuntu1.6) ...

[00:01:05] Setting up libpython3.6-dev:amd64 (3.6.9-1~18.04ubuntu1.6) ...

[00:01:05] Setting up python3.6-dev (3.6.9-1~18.04ubuntu1.6) ...

[00:01:05] Setting up libpython3-dev:amd64 (3.6.7-1~18.04) ...

[00:01:05] Setting up python3-dev (3.6.7-1~18.04) ...

[00:01:05] Processing triggers for man-db (2.8.3-2ubuntu0.1) ...

[00:01:06] Processing triggers for mime-support (3.60ubuntu1) ...

[00:01:07] Processing triggers for libc-bin (2.27-3ubuntu1.4) ...

[00:01:13] pip3 install -r requirements.txt
[00:01:15] Collecting requests (from -r requirements.txt (line 1))
[00:01:16]   Downloading https://files.pythonhosted.org/packages/2d/61/08076519c80041bc0ffa1a8af0cbd3bf3e2b62af10435d269a9d0f40564d/requests-2.27.1-py2.py3-none-any.whl (63kB)
[00:01:16] 
[00:01:16]     16% |█████▏                          | 10kB 16.5MB/s eta 0:00:01
[00:01:16]     32% |██████████▍                     | 20kB 8.7MB/s eta 0:00:01
[00:01:16]     48% |███████████████▋                | 30kB 3.6MB/s eta 0:00:01
[00:01:16]     64% |████████████████████▊           | 40kB 4.5MB/s eta 0:00:01
[00:01:16]     81% |██████████████████████████      | 51kB 2.2MB/s eta 0:00:01
[00:01:16]     97% |███████████████████████████████▏| 61kB 2.5MB/s eta 0:00:01
[00:01:16]     100% |████████████████████████████████| 71kB 2.3MB/s 
[00:01:16] Collecting urllib3<1.27,>=1.21.1 (from requests->-r requirements.txt (line 1))
[00:01:16]   Downloading https://files.pythonhosted.org/packages/4e/b8/f5a25b22e803f0578e668daa33ba3701bb37858ec80e08a150bd7d2cf1b1/urllib3-1.26.8-py2.py3-none-any.whl (138kB)
[00:01:16] 
[00:01:16]     7% |██▍                             | 10kB 19.7MB/s eta 0:00:01
[00:01:16]     14% |████▊                           | 20kB 6.1MB/s eta 0:00:01
[00:01:16]     22% |███████                         | 30kB 7.9MB/s eta 0:00:01
[00:01:16]     29% |█████████▌                      | 40kB 2.5MB/s eta 0:00:01
[00:01:16]     36% |███████████▉                    | 51kB 3.0MB/s eta 0:00:01
[00:01:16]     44% |██████████████▏                 | 61kB 3.6MB/s eta 0:00:01
[00:01:16]     51% |████████████████▌               | 71kB 4.1MB/s eta 0:00:01
[00:01:16]     59% |███████████████████             | 81kB 4.6MB/s eta 0:00:01
[00:01:16]     66% |█████████████████████▎          | 92kB 5.1MB/s eta 0:00:01
[00:01:16]     73% |███████████████████████▋        | 102kB 4.0MB/s eta 0:00:01
[00:01:16]     81% |██████████████████████████      | 112kB 3.9MB/s eta 0:00:01
[00:01:16]     88% |████████████████████████████▍   | 122kB 4.2MB/s eta 0:00:01
[00:01:16]     95% |██████████████████████████████▊ | 133kB 4.1MB/s eta 0:00:01
[00:01:16]     100% |████████████████████████████████| 143kB 2.1MB/s 
[00:01:16] Collecting idna<4,>=2.5; python_version >= "3" (from requests->-r requirements.txt (line 1))
[00:01:16]   Downloading https://files.pythonhosted.org/packages/04/a2/d918dcd22354d8958fe113e1a3630137e0fc8b44859ade3063982eacd2a4/idna-3.3-py3-none-any.whl (61kB)
[00:01:16] 
[00:01:16]     16% |█████▍                          | 10kB 17.9MB/s eta 0:00:01
[00:01:16]     33% |██████████▊                     | 20kB 3.0MB/s eta 0:00:01
[00:01:16]     50% |████████████████                | 30kB 4.0MB/s eta 0:00:01
[00:01:16]     66% |█████████████████████▍          | 40kB 4.9MB/s eta 0:00:01
[00:01:16]     83% |██████████████████████████▉     | 51kB 5.9MB/s eta 0:00:01
[00:01:16]     100% |████████████████████████████████| 61kB 4.1MB/s 
[00:01:16] Collecting certifi>=2017.4.17 (from requests->-r requirements.txt (line 1))
[00:01:17]   Downloading https://files.pythonhosted.org/packages/37/45/946c02767aabb873146011e665728b680884cd8fe70dde973c640e45b775/certifi-2021.10.8-py2.py3-none-any.whl (149kB)
[00:01:17] 
[00:01:17]     6% |██▏                             | 10kB 2.9MB/s eta 0:00:01
[00:01:17]     13% |████▍                           | 20kB 5.1MB/s eta 0:00:01
[00:01:17]     20% |██████▋                         | 30kB 5.9MB/s eta 0:00:01
[00:01:17]     27% |████████▉                       | 40kB 7.2MB/s eta 0:00:01
[00:01:17]     34% |███████████                     | 51kB 8.6MB/s eta 0:00:01
[00:01:17]     41% |█████████████▏                  | 61kB 10.0MB/s eta 0:00:01
[00:01:17]     48% |███████████████▍                | 71kB 11.2MB/s eta 0:00:01
[00:01:17]     54% |█████████████████▋              | 81kB 12.3MB/s eta 0:00:01
[00:01:17]     61% |███████████████████▊            | 92kB 13.4MB/s eta 0:00:01
[00:01:17]     68% |██████████████████████          | 102kB 9.6MB/s eta 0:00:01
[00:01:17]     75% |████████████████████████▏       | 112kB 13.6MB/s eta 0:00:01
[00:01:17]     82% |██████████████████████████▍     | 122kB 5.0MB/s eta 0:00:01
[00:01:17]     89% |████████████████████████████▌   | 133kB 5.2MB/s eta 0:00:01
[00:01:17]     96% |██████████████████████████████▊ | 143kB 5.2MB/s eta 0:00:01
[00:01:17]     100% |████████████████████████████████| 153kB 1.7MB/s 
[00:01:17] Collecting charset-normalizer~=2.0.0; python_version >= "3" (from requests->-r requirements.txt (line 1))
[00:01:17]   Downloading https://files.pythonhosted.org/packages/06/b3/24afc8868eba069a7f03650ac750a778862dc34941a4bebeb58706715726/charset_normalizer-2.0.12-py3-none-any.whl
[00:01:17] Installing collected packages: urllib3, idna, certifi, charset-normalizer, requests
[00:01:17] Successfully installed certifi-2021.10.8 charset-normalizer-2.0.12 idna-3.3 requests-2.27.1 urllib3-1.26.8
[00:01:18] python3 restapitest.py
[00:01:18] <?xml version="1.0" encoding="utf-8"?><soap:Envelope xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema"><soap:Body><AddResponse xmlns="http://tempuri.org/"><AddResult>7</AddResult></AddResponse></soap:Body></soap:Envelope>
[00:01:18] python3 restapitest2.py
[00:01:19] python3 findtag.py
[00:01:19] === Before namespaces finding
[00:01:19] <Element '{http://schemas.xmlsoap.org/soap/envelope/}Body' at 0x7f20d08548b8>
[00:01:19] <Element '{http://tempuri.org/}AddResponse' at 0x7f20d082f868>
[00:01:19] <Element '{http://tempuri.org/}AddResult' at 0x7f20d082fef8>
[00:01:19] === After namespaces finding
[00:01:19] 7
[00:01:19] python3 findrresult.py
[00:01:22] Build completed
```