            $iblock_id = \Bitrix\Iblock\IblockTable::getList([
                'filter' => [
                    'CODE' => 'site_reviews'
                ],
                'select' => ['ID']
            ])->fetch()['ID'];

            $property_id = \Bitrix\Iblock\PropertyTable::getList([
                'filter' => [
                    'CODE'      => 'EMAIL_FIELD',
                    'IBLOCK_ID' => $iblock_id
                ],
                'select' => ['ID']
            ])->fetch()['ID'];