```
/* 
 * pageSize is a configurable value per application that limits the selected data
 * pageIndex is zero based => will be translated to the index of the first requested element later
 */ 
int firstElementIndex = pageIndex * pageSize;

// <add jpql query here>
// <retrieve the result here>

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
		
Page<RecordType> page = new Page<RecordType>(); // custom class to wrap the retrieved data properly 
page.setData(result);
page.setFirstPage(isFirstPage);
page.setLastPage(isLastPage);
```

***

```
package app.persistence.entities;

import java.util.List;

public class Page<T> {
	
	private List<T> data;
	
	private boolean firstPage;
	
	private boolean lastPage;

	public List<T> getData() {
		return data;
	}

	public void setData(List<T> data) {
		this.data = data;
	}

	public boolean isFirstPage() {
		return firstPage;
	}

	public void setFirstPage(boolean firstPage) {
		this.firstPage = firstPage;
	}

	public boolean isLastPage() {
		return lastPage;
	}

	public void setLastPage(boolean lastPage) {
		this.lastPage = lastPage;
	}

}
```