https://en.wikipedia.org/wiki/List_of_Canon_products  
https://en.wikipedia.org/wiki/Canon_EOS_1300D  
https://en.wikipedia.org/wiki/Canon_EOS_2000D for 1500D/2000D  

Canon EOS 1300D
https://www.canon.co.uk/support/consumer_products/products/cameras/digital_slr/eos-1300d.aspx
no drivers available
http://www.canon.com.cn/product/1300d/spec1.html

Canon EOS 1500D was announce in Feb 2018, sales start in May 2018
http://www.canon.com.cn/news/products/2018/pr_2018_02_26-10_00_00.html  
http://www.canon.com.cn/product/1500d/spec1.html

Nice list of Canon Software on UK site
https://www.canon.co.uk/support/camera_software/

https://www.codeproject.com/Articles/688276/Canon-EDSDK-Tutorial-in-Csharp


get canon sdk working with openframeworks

https://gist.github.com/wouterverweirder/5813024 "step-by-step how to get canon eos sdk working with openframeworks / C++ on OSX"

1. Register as canon developer & download canon sdk

2. EDSDK.framework in canon sdk download doesn't seem to be working. Download the latest EOS Utility from http://usa.canon.com/cusa/support/consumer/eos_slr_camera_systems/eos_digital_slr_cameras/ for you camera. You might not have a previous EOS Utility install or a CD. You can force the installer to install EOS utility:
  1/ Copy the updater app from the dmg to your desktop
	2/ Right click and choose Show Package Contents…
	3/ Delete the file Contents/Resources/Info.datx
	4/ After that run the updater app again. You should be able to install the EOS Utility

3. Replace the EDSDK.framework from the SDK download by the one from EOS Utility:
	1/ Show Package Contents from Application/Canon Utilities/EOS Utility/EOS Utility.app
	2/ Copy Contents/Frameworks/EDSDK.framework over to YOUR_CANON_SDK_LOCATION/EDSDK/Framework (remove the previous one)
