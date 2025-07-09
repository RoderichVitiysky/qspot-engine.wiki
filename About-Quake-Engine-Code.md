To open a file stored in .pak file use
`int COM_FOpenFile(const char *filename, FILE **file, unsigned int *path_id);`

To close use a regular C function
`fclose(FILE *file);`

`Chase_active` is a variable activate third person camera.
`chase_up, chase_right, chase_active` is distance to player character.


