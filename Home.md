Welcome to the rialto wiki!
{* Файл layout.reviews.tpl *}
{extends 'layouts/layout.base.tpl'}

{block 'layout_options' append}
    {$layoutNav = [[
        activeItem => $sMenuItemSelect,
        items => [
            [ 'name' => 'all', 'url' => "{router page='reviews'}all/", 'text' => 'Все отзывы' ],
            [ 'name' => 'my',  'url' => "{router page='reviews'}my/", 'text' => 'Мои отзывы' ]
        ]
    ]]}
{/block}

{block 'layout_content'}
    ... Вывод отзывов ...
{/block}