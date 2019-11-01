```
$productProps = \Boo\Tools\Tools::getPropertiesIdByCodes(['ARTNUMBER'], OFFERS_IBLOCK_ID);
        d($productProps);
        $obItems = \Bitrix\Iblock\ElementTable::getList([
            'select' => ["ID", "NAME", 'PREVIEW_PICTURE', 'ARTNUMBER' => 'PROP_ARTNUMBER.VALUE'],
            'filter' => ['=IBLOCK_ID' => OFFERS_IBLOCK_ID, '=ID' => $arId],
            'runtime' => [
                new \Bitrix\Main\Entity\ReferenceField(
                    'PROP_ARTNUMBER',
                    \Boo\Tools\Entity\IblockElementPropertyTable::class,
                    array('=this.ID' => 'ref.IBLOCK_ELEMENT_ID', '=ref.IBLOCK_PROPERTY_ID' => new \Bitrix\Main\DB\SqlExpression('?i', $productProps['ARTNUMBER']))
                ),
                new \Bitrix\Main\Entity\ExpressionField('DETAIL_PAGE_URL', '')
            ],
            'cache' => ['ttl' => 86400]
        ])->fetchAll();
        while($item = $obItems->fetch()){
            $newEntry["~DETAIL_PAGE_URL"] = \CIBlock::ReplaceDetailUrl(static::$_metadata['iblock']['DETAIL_PAGE_URL'], $newEntry, true, 'E');
            $newEntry["DETAIL_PAGE_URL"] = htmlspecialcharsbx($newEntry["~DETAIL_PAGE_URL"]);
            $item['DETAIL_PAGE_URL'] =
            $result[] = $item;
        }
```