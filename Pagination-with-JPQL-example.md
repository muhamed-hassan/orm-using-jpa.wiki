```
/* 
 * pageSize is a configurable value per application that limits the selected data
 * pageIndex is zero based => will be translated to the index of the first requested element later
 */ 
int firstElementIndex = pageIndex * pageSize;

if (result.isEmpty()) {
	        throw new DataNotFoundException();
	    }
		
	    String countQuery = "SELECT COUNT(*) " + 
		                "FROM   Entity entity";
		
	    long totalElements = entityManager.createQuery(countQuery, Long.class)
						.getSingleResult();
		
	    int totalPages = (int) Math.ceil((totalElements * 1.0) / pageSize);		
	    boolean isFirstPage = (pageIndex == 0);
	    boolean isLastPage = ((pageIndex + 1) == totalPages);
		
	    Page page = new Page(); // custom class to wrap the retrieved data properly 
	    page.setData(result);
	    page.setFirstPage(isFirstPage);
	    page.setLastPage(isLastPage);
```