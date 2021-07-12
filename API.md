# simple 2b matrix library api

## A.set(m value, n value, new dat)
sets the data in a co-ordinate, returns deleted data

## A.fill()
will fill a matrix with zeros of deletes any overflow data, returns amount of data added

## A.flip(direction)
flips the matrix along an axis
inputs:
  'n' --> flips a matrix horizontally
  'm' --> flips a matrix vertically

## A.transpose()
transposes the matrix

## A.output()
prints the matrix out like a table

## A.get_data(type of variable)
will return the data is a certain way
inputs:
  'tuple' --> returns the data is a tuple
  'list'' --> returns the data is a n dimensional list

## A.get(m value, n value)
returns a data stored in a matrix based on position

## A.get_determinant()
returns the determinant of a matrix as an int or float

## A.get_inverse()
returns the inverse of a matrix, equivalent of A**-1

## A.get_minors()
will return a matrix of minors for a matrix

## A.get_cofactors()
returns the cofactors of a matrix

## matrix.identity_matrix(size)
will return an identity matrix of a positive integer size
