Welcome to the globallink-connect-api-python wiki!
# Introduction
The GlobalLink® Globalization Management Suite (GMS) is a modular set of translation technology products that provide an enterprise solution to help manage their localization and translation processes. The GlobalLink Suite is primarily made available to all its customers in a cloud based, Software as a Service (SaaS) model.

Translations.com provides client APIs for Java, .NET, Ruby, Python and PHP.
The client SDK contains utility methods typically needed for integration with content systems. This API internally uses SOAP to communicate with Project Director.

In this git repository you will find the Python SDK and the sample code to test it in your system prior starting development of a custom integration.

# How to get the library
The library is directly available through PyPi.
```
pip install glexchange
```

# Executing the sample code
1. you need Python 2 (this sample code has been tested using Python 2.7.3).
2. Make sure you have the following dependencies installed: suds and datetime
```
pip install suds datetime
```
3. Modify `config.py` with the config provided by a Translations.com PDM
```
url='https://a-pd-url.translations.com/PD'
username='a-pd-username'
password='a-pd-password'
userAgent='GLC.PY Sample Code Test'
sourceLanguage='source-LANG'
targetLanguages=['target-LANG1,target-LANG2']
project='PROJECT_SHORTCODE'
fileFormatProfile='FileDescriptor'
submissionPrefix='Test_PY_'
```
4. Run usage.py which by default is configured to send the files in the `./reources/en-US/`
```
send = True
retrieve=False
```
5. Once you see the files on PD modify `usage.py` to use the retrieve function
```
send = False
retrieve=True
```
6. You should  see now different target language folders in `./reources/` for the content retrieved, the content will be also pseudo-translated. In the repo we include a `./reources/de-DE/` for reference.

source string|pseudo-translated string
-------------|------------------------
|Foams - Advantages of ULS Technology|Fòòäáms - Àdväántäágêês òòf ÜLS Têêchnòòlòògy|

Further documentation for the SDK will be provided by a Translations.com PDM through a private channel.

