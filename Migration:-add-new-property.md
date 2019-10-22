`require($_SERVER["DOCUMENT_ROOT"] . "/bitrix/modules/main/include/prolog_before.php");
\Bitrix\Main\Loader::includeModule('iblock');

const PROP_CODE = 'PHONE';
$ib = Bitrix\Iblock\IblockTable::getList(['filter' => ['=CODE' => 'reviews'], 'select' => ['ID']])->fetch();

$existedProp = Bitrix\Iblock\PropertyTable::GetList(['filter' => ['=IBLOCK_ID' => $ib['ID'], '=CODE' => PROP_CODE]])->fetch();

if (empty($existedProp)) {
    $arFields = [
        "NAME" => "Номер телефона",
        "ACTIVE" => "Y",
        "SORT" => "500",
        "CODE" => "PHONE",
        "PROPERTY_TYPE" => "S",
        "IBLOCK_ID" => $ib['ID'],
        "WITH_DESCRIPTION" => "Y",
    ];

    $iblockproperty = new CIBlockProperty;
    if($PropertyID = $iblockproperty->Add($arFields))
        echo('Done! Property ID = '.$PropertyID);
    else
        echo "Error: ".$el->LAST_ERROR;
}
else
    echo "Property ".PROP_CODE." exists";`