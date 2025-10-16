# **************************************************************************** #
#                                                                              #
#                                                         :::      ::::::::    #
#    Makefile                                           :+:      :+:    :+:    #
#                                                     +:+ +:+         +:+      #
#    By: guillaumecools <guillaumecools@student.    +#+  +:+       +#+         #
#                                                 +#+#+#+#+#+   +#+            #
#    Created: 2024/11/19 15:10:35 by guillaumeco       #+#    #+#              #
#    Updated: 2024/11/19 15:36:47 by guillaumeco      ###   ########.fr        #
#                                                                              #
# **************************************************************************** #


NAME = Fixed

HEADER = ./
CC = g++
GCCFLAGS = -Wall -Wextra -Werror -std=c++98

SOURCES = main.cpp Fixed.cpp

OBJS = $(SOURCES:.cpp=.o)

all : $(NAME)

$(NAME): $(OBJS)
	@$(CC) $(GCC_FLAGS) $(OBJS) -o $(NAME)

%.o: %.cpp
	@$(CC) $(GCC_FLAGS) -c -I $(HEADER) ${@:.o=.cpp} -o $@

clean:
	@rm -f $(OBJS)

fclean:
	@rm -f $(NAME) $(OBJS)

re: fclean all

.PHONY: all clean fclean re