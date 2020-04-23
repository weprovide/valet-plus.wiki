Valet+ will look for an `.env.valet` file in the webroot of a project and will load any variables found for the current site name being loaded. Below is an example of a setup for a multi-store Magento installation.
```
<?php
  
return [
    'sitename1' => [
        'MAGE_RUN_CODE' => 'storecode1',
        'MAGE_RUN_TYPE' => 'store',
    ],
    'sitename2' => [
        'MAGE_RUN_CODE' => 'storecode2',
        'MAGE_RUN_TYPE' => 'store',
    ],
];
```
A couple of notes:
- `sitename1` is the folder name within your Valet+ parked folder with the multi-store Magento installation.
- Use `valet link sitename2` within the same folder as `sitename1` to also link `sitename2.test` to the same installation.
- Make sure you update the base URLs within Magento's config.