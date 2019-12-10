'''
        $params = [
            'filter' => ['ID' => $this->elementId],
            'select' => [
                'ID',
                'NAME',
                'IBLOCK_ID',
                'DETAIL_PAGE_URL' => 'IBLOCK.DETAIL_PAGE_URL',
                'CODE',
                'SECTION_CODE' => 'IBLOCK_SECTION.CODE',
                'IBLOCK_SECTION_ID'
            ],
        ];

        if ($arElement = ElementTable::getRow($params)){
            Loader::includeModule('search');
            $data = [
                'DATE_CHANGE' => ConvertTimeStamp(time(), 'FULL'),
                'TITLE' => $arElement['NAME'],
                'SITE_ID' => 's1', //SITE_ID передает 'ru'
                'PARAM1' => 'catalog',
                'PARAM2' => CATALOG_IBLOCK_ID,
                'URL' =>  \CIBlock::ReplaceDetailUrl($arElement['DETAIL_PAGE_URL'], $arElement, false, 'E')
            ];
            \CSearch::Index('iblock',  $this->elementId, $data,false);
        }
'''