rvProjects.addOnScrollListener(object : ScrollListener(lManager) {
            override fun getTotalPageCounts(): Int {
                return numOfPages
            }

            override fun isLastPage(): Boolean {
                return isLastPage
            }

            override fun isLoading(): Boolean {
                return isLoading
            }

            override fun loadMoreItems() {
                loadNextPage()
            }
        })