This is a step by step guide on how to implement the filter service.

- [FilterManager](#filtermanager)
- [Wizard](#wizard)
- [Controller](#stepcontroller)
- [Routes](#routes)
- [View](#view)

### FilterManager
##### All filterhandlers that you create are managed by a filtermanager. You should create your own FilterManager by extending Bendani\PhpCommon\FilterService\Model\FilterManager. All the FilterHandlers that should be managed are given to the constructor in an array.

	<?php

	use Bendani\PhpCommon\FilterService\Model\FilterManager;

	class BookFilterManager extends FilterManager
	{

    		public function __construct()
    		{
        		$filters = array(new BookTitleFilterHandler(),
            		new BookCountryFilterHandler(),
            		new BookLanguageFilterHandler(),
            		new BookGenreFilterHandler(),
            		new BookRetailPriceFilterHandler(),
            		new BookPublisherFilterHandler(),
            		new BookOwnedFilterHandler(),
            		new BookReadFilterHandler(),
            		new BookRatingFilterHandler(),
            		new BookReadingYearFilterHandler(),
            		new BookReadingMonthFilterHandler(),
            		new BookBuyPriceFilterHandler(),
            		new BookGiftFromFilterHandler(),
        		);
        		parent::__construct($filters);
    		}
	}