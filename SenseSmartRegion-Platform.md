The SenseSmartRegion Platform (SSRP) developed by LTU is an IoT-based middleware platform for efficient integration of IoT devices in a smart region.  The aim of SSRP is IoT data collection, storage, and usage in a standardized manner. Further, we foresee augmented reality as a unique technology for IoT data visualization as we use it in conjunction with the SSRP.
In doing so we aim to build a smart region platform that fosters active participation from stakeholders such as local municipalities and local companies. 

We built the SSRP based on the European Commission backed FIWARE platform and host it on both private and public clouds. The figure below shows the SSRP.

![SenseSmartRegion Platform](https://github.com/kamra/SSiO/blob/master/SSSRP.png)

We have done extensive testing and realized it limits. 


We are now in the process of 

Major components are as follows:
1. [Context Broker -Orion (data management)](https://github.com/kamra/SSiO/wiki/Using-Context-Broker)
2. [KeyRock Identity Management (authentication and authorization)](https://github.com/kamra/SSiO/wiki/AAA:-Keyrock-Identity-Management) 
3. [PEP Proxy -  WILMA (authentication and authorization)](https://github.com/kamra/SSiO/wiki/AAA:-PEP-Proxy-(WILMA))
4. [Cygnus (data persistence)](https://github.com/kamra/SSiO/wiki/AAA:-PEP-Proxy-(WILMA))
5. [SSR Gateway](https://github.com/kamra/SSiO/wiki/SenseSmartRegion-Gateway)