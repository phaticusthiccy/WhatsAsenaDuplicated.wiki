
## BİLGİLENDİRME ℹ️
```diff
Botu kurmak için 2 cihaza ihtiyacınız var!
İşlemleri, botu kuracağınız cihazdan değil;
İkinci bir cihazdan yapacaksınız!
```
```AMP
Botu kuracağınız cihazdan sadece aldığınız QR kodu okutacaksınız!
Diğer tüm işlemler ikinci cihazdan yapılacak!
```
##

1. Öncelikle cihazınız android ise [Termux](https://play.google.com/store/apps/details?id=com.termux) indirelim.

IOS cihazlar QR kod almak için online yöntemi kullanabilir! ISH Yöntemi stabil değildir. Yazının devamında işlemler yazıyor..

Eğer PC üzerinden yapıyorsanız, “Powershell” uygulamasını yönetici olarak açın.

## 

2. Kodlarımızı yapıştıralım;

_Termux:_ 

`bash <(curl -L https://t.ly/tHxh)`

**Alternative:** `bash <(curl -L https://bit.ly/32OLsKl)`

**Online QR:**  [Online QR](https://repl.it/@phaticusthiccy/WhatsAsena-QR#index.js)

_iOS:_ 

`IOS Cihazlar QR kod almak için online yöntemi kullanabilirler.` [Online QR](https://repl.it/@phaticusthiccy/WhatsAsena-QR#index.js)

*Yada şu kodları ISH üzerinde kullannilirler:*

`apk update && apk add --update nodejs npm git python2 && git clone https://github.com/phaticusthiccy/WhatsAsenaDuplicated && cd WhatsAsenaDuplicated && npm install && node qr.js && node bot.js`


_Windows 10:_ 

`Invoke-Expression (New-Object System.Net.WebClient).DownloadString('https://gitlab.com/phaticusthiccy/whatsasenaduplicated-kurulum/-/raw/master/win10.ps1')`

Eğer size Y/N gibi sorular sorursa hepsine Y yazın. Tüm işlemler sorunsuz olursa karşınıza bir QR kodu çıkacaktır, bu QR kodunu WhatsApp uygulamasında okutmamız gerekmektedir. İşlem ise çok basit;

##

3. WhatsApp'ı açalım.
Yukarıdaki üç noktaya tıklayalım.
WhatsApp Web seçelim.

![Örnek](https://i.hizliresim.com/XN2aqJ.jpg)

QR kodunu okutalım.
Ardından bize *ASENA;;;* ile başlayan bir uzun kod verecektir. Bu _AsenaDev_ ekibi tarafından özel olarak tasarlanmış String Session'dır. 
Bunu kopyalayalım.

##

4. Aşağıdaki Butona Tıklayalım. Ve adımları takip edelim.

[![Deploy](https://www.herokucdn.com/deploy/button.svg)](https://heroku.com/deploy?template=https://github.com/phaticusthiccy/WhatsAsenaDuplicated)

Aldığınız kodu `ASENA_SESSION` bölümüne yapıştıralım. Bizden istenilen bölümleri dolduralım. Asena Session,
Heroku API Key ve App Name unutmayın. **app name** ile **HEROKU_APP_NAME** kısmı aynı olacak! Region kısmını ise kullandığınız numaranın alan koduna göre seçin!
[(API KEY Almayı Bilmiyorsanız Buraya Basın)](https://t.me/herokuapikeyscraper)

##

5. Deploy basalım ve biraz bekleyelim. Deploy işlemi internet hızınıza ve kullandığınız tarayıcıya göre 3 ila 8 dakika arasında değişmektedir.

Ardından karşımıza **Manage App** butonu çıkacaktır. Ona basalım. Daha sonda ise Dyno açalım.
[Dyno açmayı bilmiyorsan buraya bakabilirsin!](https://t.me/herokudynoonscraper)

İlk kurulumda logda size hatalar verebilir. Eğer `✅ Plugin Installed` yazısını görürseniz botunuz çalışıyor demektir! Aksi takdirde yardım gurubumuza log kaydını atarak bizden yardım isteyin. 

Yardım Grubu: [Telegram](https://t.me/asenaremaster)

Botunuz hazır! Komutlar hakkında bilgi almak için `.asena` yazabilirsiniz.

#

```js
Unutmayın bot açık kaynak kodludur!
Bot üzerinde yaptığımız tüm değişikliklerden siz sorumlusunuz! 
Bot sadece bir altyapıdır!
```
