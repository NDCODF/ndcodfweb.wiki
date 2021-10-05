請先安裝 CentOS 7 的最新版（建議安裝 Minimal 版本），系統安裝完成後請以一般使用者身份登入，並執行以下指令更新系統並安裝必要的軟體：

`sudo yum upgrade -y`

`sudo yum install vim net-tools unzip wget -y`

停用 SELinux：

`sudo vim /etc/selinux/config`

並將 `SELinux=enforcing` 這行改為 `SELinux=disabled`

然後下載並安裝編譯時需要的軟體：

`wget http://free.nchc.org.tw/ndc.odf/NDCODFWEB-V1.7.zip`

`unzip NDCODFWEB-V1.7.zip`

`cd NDCODFWEB-V1.7/ndcodfsys`

`sudo yum localinstall ./*.rpm`

`cd ../poco`

`sudo yum localinstall ./*.rpm`

`sudo yum install epel-release -y`

`sudo yum upgrade -y`

`sudo yum install git yum-utils libpcap libcap-devel poco-devel ccache python36-polib python36-lxml -y`

`sudo yum install libtool gcc-c++ fontconfig-devel cppunit-devel pam-devel rpm-build -y`

`curl -fsSL https://rpm.nodesource.com/setup_lts.x | sudo bash -`

`sudo yum install nodejs -y`

然後執行 `reboot` 重新啟動系統，重新啟動後，執行以下指令將 ndcodfweb 的原始碼下載下來：

`git clone https://github.com/NDCODF/ndcodfweb.git`

開始編譯 ndcodfweb：

`cd ndcodfweb`

`./autogen.sh`

`./configure`

`make dist`

`rpmbuild -tb ndcodfweb-x.x.x.tar.gz`

其中 ndcodfweb-x.x.x.tar.gz 會類似 ndcodfweb-1.1.16.tar.gz，請在輸入 rpmbuild -tb ndcodfweb- 後按幾下 Tab 鍵就會出現完整的檔案名稱。

上面的指令執行完畢後，再執行以下指令就可以看到編譯好的 RPM 安裝檔：

`cd ~/rpmbuild/RPMS/x86_64`

`ls`