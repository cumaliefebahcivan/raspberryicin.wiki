# Github'a bir dosya göndermek için yaptığım aşamalar şunlar:
### Göndermek istediğin projenin içine gir
1. **git init**
>Projenin içinde bir repo oluşturur.
2. **git add** ***x*** 
>x = devamında güncelliyeceğimiz dosya.
>Dizinin altındaki tüm dosyaları seçmek için x yerine *.* koyulabilir.
3. **git commit -m "*x*"**
>x = eklemek istediğiniz yorum(zorunlu değil).
4. **git remote add origin https://github.com/x**
>x = github'ın size verdiği adres
5. **git push -u origin master**
>Gönderme komutu.


# Github'tan bir dosya indirmek için yaptığım tek komut:
1. **git clone** ***x***
>x = indireceğiniz yerin sitesi.


# Github'a gönderdiğimiz kodu güncellemek için:
### Güncellemek istediğin projenin içine git
1. **git add** ***x*** 
>x = devamında güncelliyeceğimiz dosya.
>Dizinin altındaki tüm dosyaları seçmek için x yerine *.* koyulabilir.
2. **git commit -m "x"**
>x = eklemek istediğiniz yorum(zorunlu).
3. **git push -u origin master**
>Kodu günceller.

# Github'tan önceden yüklediğimiz dosyanın yeni sürümünü yüklemek için tek komut:
### Güncellemek istediğin projenin içine git
1. **git pull**
>Direkt yeni sürümünü indirir.

# EK OLARAK Raspberry Pi'ya bağlanmak için :
1. Git bash'a girin 
2. **ssh** **``pi@192.168.x.x``**
>x yerine ip adresi her neyse.
3. **Sonra passaword kısmına pi'ın şifresini girin**



## BUGÜN ÖĞRENDİKLERİM BU KADAR UMARIM İLERDE İŞİMİZE YARAR :)
