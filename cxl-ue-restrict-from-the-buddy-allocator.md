One useful improvement would be to explain this explicitly in Patch 1:

Unlike memory_failure(), which removes an already-online free page through take_page_off_buddy(), a pre-online poison consumer acts before the page is released by __free_pages_core(). There is therefore no buddy page to take back and no mapping to unmap.
