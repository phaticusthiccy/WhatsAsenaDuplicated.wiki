

Termux veya iSH indirelim. Eğer pcden yapıyorsanız; Powershell yönetici olarak açalım.
Kodlarımızı yapıştıralım;
Termux: bash <(curl -L https://t.ly/qYqy)
iOS: iOS desteği gelmedi.
Windows 10: Invoke-Expression (New-Object System.Net.WebClient).DownloadString('https://gitlab.com/Quiec/whatsasena/-/raw/master/windows.ps1')
Eğer size Y/N gibi sorular sorursa hepsine Y yazın. Tüm işlemler sorunsuz olursa karşınıza bir QR kodu çıkacaktır, bu QR kodunu WhatsApp uygulamasında okutmamız gerekmektedir. İşlem ise çok basit;
WhatsApp'ı açalım.
Yukarıdaki üç noktaya tıklayalım.
WhatsApp Web seçelim.
QR kodunu okutalım.
Ardından bize ASENA;;; ile başlayan bir uzun kod verecektir. Bu AsenaDev ekibi tarafından özel olarak tasarlanmış String Session'dır. Bunu kopyalayalım.
Bu adrese gelip mor butona tıklayalım.
Aldığınız kodu ASENA_SESSION bölümüne yapıştıralım. Asena Session
Heroku API Key ve App Name unutmayın. Güncelleme için şarttır. Bunu Asenada nasıl aldığınızı bildiğiniz için geçiyorum.
Deploy basalım ve biraz bekleyelim.
Dyno açalım. (Bilmiyorsan buraya bakabilirsin!)
Botunuz hazır! Komutlar hakkında bilgi almak için .asena yazabilirsiniz. Unutmayın bot hala betada hataları & istekler için bana Telegram üzerinden ya da Destek grubuna yazabilirsiniz.

