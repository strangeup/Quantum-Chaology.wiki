## [Potential Well Functions]

    int matrixElement(int i,int j,int k,int l); //returns unreduced matrix element

Takes an ( i , j , k , l ) tensor element from the problem (with all zeros included) and returns the value of the matrix element due to the defining finite difference algorithm.
    
     bool pointInWell(int y, int x); //checks if point in the potential well

Checks to see if point ( y , x ) is within the potential well. Will possibly be supplanted by a class.
 
    int numberPoints(); //returns number of points in the potential well

Returns the number of points in the well by iterating through possible values and calling pointInWell.

    void wrap(vector<int> &indexLookup); //wrapping function (passed by ref)

Wraps all nonzero points in a vector. The position in the vector labels position in the well with zeros not included in the indexing, the value of the vector is y * Nx + x which labels position in well including the zeros.

    void wrap( boost::unordered_map<int,int> &indiceLookup); //wrapping function (passed by ref)

Wraps all nonzero points in an unordered map (more logically). The key in the vector labels the position including zeros ( y * Nx + x ) the value labels position in the well with zeros not included in the indexing.

    int unwrap(int gridPoint, char index); //returns index specified by combined index ijkl

Returns a 'row' or 'column' (i or j) from the rank 4 tensor from the combined index Nx * i + j

## Output Functions

    void printEigenvalues(const vector <double>&vec, const string name, const char=','); //prints vector
    template <typename boost_ublas_matrix>
    void printMatrix(const boost_ublas_matrix& mat, const string outputFilename, const char delimiter=',');//prints matrix
    void printWell(const string filename, const char=','); //prints potential well
    void printEigenvectors(const ublas::matrix<double> mat, const string name, const char=','); //prints vectors
    void printEigenvectors(const vector<vector <double> >& evecs, const char delimiter); //prints out vectors


Prints the object to a file. Optional delimiter. Eigenvectors may be modified for template arguments  
    
    void printWell(); //shows the potential well used in terminal

Prints the well to the terminal renamed from saywell as of shuffle update.

## Utility Functions

     void text(const string str); //flush text in terminal
     string int2string(int Integer); //converts int to string

Fairly self explanatory. Text needs a little tweaking.

     string namingConvention(); //naming convention for files

Names files such that all of important information for reproduction of data is conveyed.

     string file_extension(const char& delimiter); //returns the file extension deduced from delimiter

returns an extension deduced from a delimiter;

## Main Body Functions

    void correlationFunction(); //for correlation data
    void spectralAnalysis(); //for spectral data
    void arpack_solve(); //for sparse solve using shift invert

Main function calls, these set-up the problem and then call the print functions etc.

     double reducedElement(int i, int j, int k, int l); //reduced matrix element

Takes an ( i , j , k , l ) tensor element from the original problem (with all zeros included) and returns the value of the corresponding point in the mapped matrix (with zeros removed) with symmetry arguments taken into account (see [my report](https://github.com/strangeup/Quantum-Chaology/blob/master/Theory/Project_1.pdf) for discussion).

     void nonZeroElem(vector<pair <int,int> > &nonZeros); //non zero i-j combinations 

Adds all possible non zero i,j combinations to empty list for fast assignment.

     template <typename boost_ublas_matrix>
     void make_Matrix(boost_ublas_matrix &Mat, vector< pair<int,int> >& nonZeros);

Matrix assigment. Will accept any boost matrix and assigns from the list of non zero elements. If using a non sparse matrix make sure the matrix passed in is filled with zeros.
## Correlation Specific Functions

    int periodicBounds(int index); //maps generic index into periodic matrix index

Implements periodic boundaries (unused currently).

    void nonzeroMaps(vector<pair <int,int> > &nonZeros, sparse_matrix &map_init); //"sparse" matrix
    
Initialises "sparse matrix" type of unordered_map<pair<int,int>,<double> > and assigns values

    void crossCorrelation(sparse_matrix &map_init, sparse_matrix &map_cmpr, sparse_matrix &map_cross);//calculates cross correlation

Calculates cross correlations.

    double autoCorrelation(sparse_matrix &map_init); //calculates autocorrelation

Calculates autocorrelation (unused currently).
    void printCorrelation(sparse_matrix &map_cross, double autoCorr, char flag);

Prints correlation data.
    
    void periodicSolutions(sparse_matrix &map_cross,int &x,int &y, double &cross, int N);

Another implementation of periodic boundaries (unfinished).