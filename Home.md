#ファームウェアアップロード手順

####0.ファームウェアダウンロードし、ローカルに展開
http://downloadmirror.intel.com/24698/eng/edison-image-ww05-15.zip

####1.Edisonの接続

####2.


#EdisonのWiFi設定

####1.Edisonの接続

EdisonのACアダプタとUSBコンソールケーブルを接続
![イメージ](https://s3-ap-northeast-1.amazonaws.com/hideyypub/IMG_4501.png)

####3.シリアルで接続

xxxxxxは環境依存。
```
$ cu -s 115200 -l /dev/tty.usbserial-xxxxxx
```

####4.ログイン
```
edison: root
password: <空エンター>
```

####5.WiFi設定
configure_edisonコマンドを実行し、スキャンで10秒待つ。
```
$ configure_edison --wifi
Configure Edison: WiFi Connection                                                                                               
                                                                                                                                
Scanning: 5 seconds left                                                                                                        
                               
```

スキャンが終わるとSSIDが表示されるので、該当のSSIDの番号を入力し、Enter
```
0 :     Rescan for networks                                                                                                     
1 :     Exit WiFi Setup                                                                                                         
2 :     Manually input a hidden SSID                                                                                            
3 :     Mobile                                                                                                                  
4 :     Guest                                                                                                                   
5 :     AVcontrol                                                                                                               
6 :     ilaw                                                                                                                    
7 :     wpa2                                                                                                                    
                                                                                                                                
                                                                                                                                
Enter 0 to rescan for networks.                                                                                                 
Enter 1 to exit.                                                                                                                
Enter 2 to input a hidden network SSID.                                                                                         
Enter a number between 3 to 7 to choose one of the listed network SSIDs: 4 <---入力
```

Yを入力
```
Is Guest correct? [Y or N]:    
```

パスワードを入力
```
Password must be between 8 and 63 characters.                                                                                   
What is the network password?:   <---パスワードを入力
```

接続完了！
```
Initiating connection to Guest. Please wait...                                                                                  
Attempting to enable network access, please check 'wpa_cli status' after a minute to confirm.                                   
Done. Please connect your laptop or PC to the same network as this device and go to http://192.168.5.217 or http://edison1.local
 in your browser.                                                                                                               
root@edison1:~#             
```