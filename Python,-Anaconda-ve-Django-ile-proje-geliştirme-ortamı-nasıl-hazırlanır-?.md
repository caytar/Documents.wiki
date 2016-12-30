Öncelikle çalışma bilgisayarınıza Ubuntu tabanlı bir Linux dağıtımını seçminiz ileride işinizi kolaylaştıracağından Ubuntu LTS tabanlı bir dağıtım tavsiye ediyorum. Ben Linux Mint 18.1 kullanıyorum. Python bende kurulu olduğu için doğrudan Anaconda kurulumuna başladım ama sizde bulunmuyorsa _Synaptic_ veya _apt-get install_ ile _python 3_ kurabilirsiniz.

# 1. Anaconda kurulumu
[https://www.continuum.io/downloads](https://www.continuum.io/downloads) adresinden kurulum dosyasını indirin. Daha sonra bir terminal açıp dosyayı indirdiğiniz yerde aşağıdaki komutu çalıştırabilirsiniz (normal kullanıcı olarak çalıştırın) :

`./Anaconda3-4.2.0-Linux-x86_64.sh`

Çalıştırılabilir bir dosya değilse, yani hata aldıysanız :

`chmod 755 Anaconda3-4.2.0-Linux-x86_64.sh`

komutu sonrasında tekrar yüklemeye çalışın. Ben anaconda3 dizinine yükledim. Sonra burayı PATH'e ekledim (ev dizini altındaki .bashrc dosyasının sonuna bir satır ekleniyor) :

`echo "export PATH=/home/aaa/anaconda3/bin:\$PATH" >> .bashrc`

# 2. Conda ile ortam (_environment_) hazırlama
Conda ile birçok uygulama ve kütüphanenin versiyonları arasında geçiş yapmak mümkün olmaktadır. Aşağıdaki komut ile _env_blog_ adında en son versiyonları içeren bir ortam oluşturun önce :

`conda create -n env_blog python django mongodb redis sqlite` 

Aşağıdaki komut ile oluşturduğunuz ortamları listeleyebilirsiniz :

`conda info --envs`


Aşağıdaki komut ile daha önce oluşturduğunuz bir ortamı aktifleştirebilirsiniz :

`source activate env_blog`


Aşağıdaki komut ile de aktif olarak kullandığınız ortamdaki uygulama/paketlerin versiyonlarını listeleyebilirsiniz :

`conda list`



# 3. Pip ile eksik olan paketleri kurmak
Conda ile kuramadığınız paketleri pip ile kurabilirsiniz. İleriki projelerde mongodb kullanmayı düşündüğüm için _mongoengine_ adlı paketi aşağıdaki komut ile yükleyebilirsiniz :

`pip install djangorestframework`


Bir de djangorestframework'ü kuruyoruz :

`pip install djangorestframework`



