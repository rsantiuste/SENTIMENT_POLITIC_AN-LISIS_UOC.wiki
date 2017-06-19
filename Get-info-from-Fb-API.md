install.packages("devtools")
library(devtools)

install_github("Rfacebook", "pablobarbera", subdir="Rfacebook")

install_github("Rfacebook", "pablobarbera", subdir="Rfacebook")

require (Rfacebook)

fb_oauth <- fbOAuth(app_id="822240884599005", app_secret="0a59162b08740387edc338297e1b97e6",extended_permissions = TRUE)

save(fb_oauth, file="fb_oauth")

load("fb_oauth")

#Obterner mis datos de Fb
me <- getUsers("me",token=fb_oauth)

#Obtener la información de mis amigos
my_friends <- getFriends(token=fb_oauth, simplify=TRUE)

#Dibujar una matriz que muestre la visculación entre amigos con nodos
mat <- getNetwork(token=fb_oauth, format = "adj.matrix")
dim(mat) # dimension of matrix