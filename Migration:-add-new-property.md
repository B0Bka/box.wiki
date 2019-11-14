```
use \Bitrix\Iblock\PropertyTable;

$APPLICATION->SetTitle('Новая страница');
$APPLICATION->SetPageProperty('title', '');
$APPLICATION->SetPageProperty('description', '');

\Bitrix\Main\Loader::IncludeModule("iblock");

function create_iblock_props()
{
    $propsCount = PropertyTable::getCount(['=CODE' => ['SORT_AVERAGE_CHECK', 'DONT_RECOUNT_SORT']]);
    d($propsCount);
    if ($propsCount <= 0)
    {
        $ibp = new CIBlockProperty;

        $arProps[] = Array(
            "NAME" => "Не пересчитывать сортировку",
            "ACTIVE" => "Y",
            "SORT" => 510,
            "CODE" => "DONT_RECOUNT_SORT",
            "PROPERTY_TYPE" => "L",
            "LIST_TYPE" => "C",
            "FILTRABLE" => "Y",
            "VALUES" => array(
                array(
                    'SORT' => 10,
                    "VALUE" => "Да",
                    'XML_ID' => 'Y'
                ),
            ),
            "IBLOCK_ID" => CATALOG_IBLOCK_ID
        );
        $arProps[] = Array(
            "NAME" => "Сортировка по среднему чеку",
            "ACTIVE" => "Y",
            "SORT" => 511,
            "CODE" => "SORT_AVERAGE_CHECK",
            "PROPERTY_TYPE" => "S",
            "IBLOCK_ID" => CATALOG_IBLOCK_ID
        );
        foreach($arProps as $arFields)
        {
            $propId = $ibp->Add($arFields);
            if ($propId > 0)
            {
                $arFields["ID"] = $propId;
                $arCommonProps[$arFields["CODE"]] = $arFields;
                echo "&mdash; Добавлено свойство ".$arFields["NAME"]."<br />";
            }
            else
                echo "&mdash; Ошибка добавления свойства ".$arFields["NAME"]."<br />";
        }
    }
    else
        echo "&mdash; Для данного инфоблока уже существуют свойства<br />";

    return $arProps;
}

create_iblock_props();
```