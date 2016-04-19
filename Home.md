**Data issues to be addressed:**

- Dropped Coverage:  Currently do not have a satisfactory to deal with such instances.  Old ratings and pt's are left in the "updated_ratings" table, which can lead to problems with street-high/low, and pt quartile calculations.

- Stock splits:  PT's are only updated when a new call is made, thus they are not adjusted for when a company has a stock split, or other corporate action that might alter the base price of the security.  
