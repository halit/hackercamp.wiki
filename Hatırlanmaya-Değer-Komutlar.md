`git remote set-url origin git@github.com:kullanıcı_adı/kullanıcak_repo.git` - ssh key girdik kullanıcı_adı,şifre isterse

`git checkout dosya_ad`	      Clone'ladığımızdaki haline çevirir

`git diff dosya_ad` 	      Yapılan değişiklikleri gösterir

`git status `		      Tüm yapılan değişiklikler 

`git config --global -list`   Config'leri listele

`ssh-keygen`                  Yeni keygen oluştur

`ssh-add id_rsa`	      ssh ekleme

`eval 'ssh-agent -s'`	      shh add komutunda hata alırsak

(ssh-agent -s kısmının tırnakları \` bunlarla olucak)

`ssh -T git@github.com`	      Siteye ssh keyi ekledikten sonra aktifleştirmek için

`git reset doya_adi`	      Değişiklikleri geri al(commit'lemeden önce)

`git reset logdanalınancommit_id`   Değişiklikleri geri al (commit'den sonra)

`git log -2` 		      Son 2 commit'i göster (id'lerle beraber)

**Commit'leyip Push'ladıysak alttaki 2 satır ile geri alabiliriz**

`git reset --hard commit_id`         Head commit değişiyoruz(girdiğimiz id head olucak)

`git push origin master --force`     Head commit'e kadar olanlar kalıcak şekilde üstünü siliyoruz

**Herhangi bir yerden Commit düzeltme**

`git revert commit_id`		     İptal edilicek commit'in id'si girilir