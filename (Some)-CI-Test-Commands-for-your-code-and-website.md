
Sometimes its good to view a lighthouse report based on the browser render of your code...

Your code may be linted 100% and perform wonderfully, but how does it perform once rendered?
Leveraging lighthouse from Google, you can view such a report
```
npm i -g lighthouse;
URL="your-url-here";
lighthouse $URL --view --save-assets --enable-error-reporting --verbose --chrome-flags="--allow-insecure-localhost --ignore-certificate-errors"
```
