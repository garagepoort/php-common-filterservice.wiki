This is a step by step guide on how to implement the filter service.

- [FilterManager](#filtermanager)
- [FilterHandler](#filterhandler)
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

##### If you want to execute a filter on an eloquent builder simple call the handle method of the FilterManager.

	$books = $this->bookFilterManager->handle($filter['id'], $books, $filter['value'], $filter['operator'])

### FilterHandler
##### Every filter you want to create should extend the FilterHandler. I will explain the different types of FilterHandlers below. But for now let us just create a simple TextFilterHandler. For example filtering by title of book.

##### The filter mechanisme is constructed by using the eloquent builders. Every filter just extends the eloquent builder with a where clause. If you want to execute the filter just call the handleFilter method. Normally you should not call this method as this is handled by the [FilterManager](#filtermanager).

- getFilterId() -> should return a unique identifier for this filter.
- getType() -> returns the type of the filter. Will go more in depth below.
- getField() -> returns the translation that should be shown to the user.
- getSupportedOperators() -> returns all operators that this filter can handle.
- getGroup() -> you can group filters. This can be handy if you have many filters and you want to show them to the user in a clean way. **If you return more then one operator. The user will be able to choose from a dropdown the desired operator. If only one is returned the user will not see this dropdown**
- joinQuery() -> if your filter has to join to a specific table this can be done here. By doing the join in the filter this will improve performance when the filter is not used. 

##### The code

	<?php

	use Bendani\PhpCommon\FilterService\Model\FilterHandler;

	class BookTitleFilterHandler implements FilterHandler
	{
    	public function handleFilter($queryBuilder, $value, $operator)
    	{
        	return $queryBuilder->where("book.title", "LIKE", '%'.$value.'%');
    	}

    	public function getFilterId()
    	{
        	return "book-title";
    	}

    	public function getType()
    	{
        	return "text";
    	}

    	public function getField()
    	{	
        	return "Titel boek";
    	}

    	public function getSupportedOperators()
    	{
        	return array("="=>FilterOperator::EQUALS);
    	}

    	public function getGroup()
    	{
        	return "book";
    	}

    	public function joinQuery($queryBuilder)
    	{
        	return $queryBuilder;
    	}
	} 

### Front End
##### To include the javascript filter library and the css import the following scripts into your page.

	{{ HTML::script('packages/bendani/php-common/filter-service/filters.min.js') }}
	{{ HTML::style('packages/bendani/php-common/filter-service/filters.min.css') }}

