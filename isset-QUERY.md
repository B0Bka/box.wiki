`
`    private function isOrderQuick(int $orderId) : bool`
    `{`
        `$q = \Bitrix\Sale\Internals\OrderPropsValueTable::query()`
            `->setSelect(['ID'])`
            `->where([`
                `['ORDER_ID', $orderId],`
                `['CODE', 'ORDER_TYPE']`
                `])`
            `->whereIn('VALUE', self::QUICK_ORDERS)`
            `->setLimit(1);`
            
        `return (bool) ($q->exec()->getSelectedRowsCount() > 0);`
    `}`
`