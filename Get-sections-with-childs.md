``
    protected function getSections($sectionId)
    {
        $result = [];
        $leftMargin = 0;
        $rightMargin = 0;
        $q = \Bitrix\Iblock\SectionTable::query();
        if (is_array($sectionId)) {
            $q->whereIn('ID', $sectionId);
        }
        else {
            $q->where('ID', $sectionId);
        }
        $arSections = $q->setSelect(['LEFT_MARGIN', 'RIGHT_MARGIN', 'ID'])
            ->where([
                ['IBlOCK_ID', CATALOG_IBLOCK_ID],
                ['ACTIVE', 'Y']
            ])
            ->setCacheTtl(86400)
            ->exec()->fetchAll();

        foreach ($arSections as $section) {
            if ($section['RIGHT_MARGIN'] - $section['LEFT_MARGIN'] <= 1) {
                $result[] = $section['ID'];
            }
            else {
                $arParents[] = $section;
                //Вибрати мінімальний LEFT_MARGIN і максимальний RIGHT_MARGIN
                $leftMargin = ($section['LEFT_MARGIN'] < $leftMargin ? $section['LEFT_MARGIN'] : $leftMargin) ?? $section['LEFT_MARGIN'];
                $rightMargin = ($section['RIGHT_MARGIN'] > $rightMargin ? $section['RIGHT_MARGIN'] : $rightMargin) ?? $rightMargin;
            }
        }

        if (!empty($arParents)) {
            $arSections = \Bitrix\Iblock\SectionTable::query()
                ->where([
                    ['LEFT_MARGIN', '>', $leftMargin],
                    ['RIGHT_MARGIN', '<', $rightMargin],
                    ['IBlOCK_ID', CATALOG_IBLOCK_ID]
                ])
                ->setSelect(['ID', 'LEFT_MARGIN', 'RIGHT_MARGIN'])
                ->setCacheTtl(86400)
                ->setOrder(['LEFT_MARGIN' => 'ASC'])
                ->exec()->fetchAll();

            foreach ($arParents as $parent) {
                $item = array_filter($arSections, function ($section) use ($parent) {
                    return $section['LEFT_MARGIN'] > $parent['LEFT_MARGIN'] && $section['RIGHT_MARGIN'] < $parent['RIGHT_MARGIN'];
                });
                $result = array_merge($result, array_column($item, 'ID'));
            }
        }

        return $result;
    }
``